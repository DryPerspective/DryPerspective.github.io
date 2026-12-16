---
date: '2026-12-16T20:27:53Z'
draft: false
title: 'Profiling Type Erasure Techniques'
summary: "Examining the cost of type erasure, and whether trying to be clever helps or hinders you"
tags: ["c++", "type-erasure", "performance", "profiling", "optimisation", "virtual-functions", "variant", "any"]
---

Let's say you need to publish messages from one part of your system to another. You might have a user-level class which looks like this:

```cpp
class Publisher{
    //...
    public:
    template<typename MessageType>
    void send(std::string_view topic, MessageType message){
        std::byte buf[MSG_BUFFER_SIZE];
        auto size = serialise(message, buf, std::size(buf));   // Cares about the message type
        wire_.send(topic, buf, size);                          // Only sees bytes
    }
};
```

With, presumably, other functions for subscribing, checking the state of the world, and so on all following the same structure. Now, being a good C++ developer you are conscious of making sure your code is unit tested, but this is harder than it looks. Whatever messaging system you use is too heavy to be spun up inside a basic test harness, so you need to mock it out. This leaves you with two different and distinct types, a real publisher and its mock.

This brings us to our primary problem. How do you construct your code to use the real publisher for real code and the mock publisher for testing? The simplest and most obvious answer is to template on it:

```cpp
template<typename PublisherType>
class FirstService{ ... };

template<typename PublisherType>
class SecondService{ ... };

template<typename PublisherType>
class ThirdService{ ... };
```

This comes with no runtime overhead, is simple enough to implement, and is not an unsensible way to do this. However, even this small example shows the problem - at scale your templates go viral. Everything must be a template, your full implementation must be parsed in each TU that uses it, your compile times shoot up and your code becomes just that much harder to reason about. And if any of your users of the publisher are themselves templates then you have one extra template parameter to get in the way of deduction and clean syntax. At scale, it can even mean that more and more things need to be tightly coupled to fit inside the template. The zero overhead path comes with real engineering costs.

Suppose you're willing to pay a tiny bit of performance for easier code. To avoid viral templates, you want to wrap or erase the type difference and summon up the correct publisher when the time comes. The criteria:

* The top level service must not be a template.
* It must be easy to construct a service which really does publish messages, and easy to set up a test harness which constructs a mock version.
* We should minimise the performance cost of this type erasure.

The third one of these is the interesting one, and the primary focus of this post. What performance cost do the various techniques for type erasure come with? And if we engineer some clever tricks to hint to the compiler what it should be doing, will they make things better or worse?

To profile each approach, I ran the code across several optimisation levels (unoptimised, `-O2`, and release `-O2 -flto`; unoptimised results are shown for gcc only) on three microarchitectures: AMD Zen 2 (a 2021 laptop chip), and the Golden Cove performance core and Gracemont efficiency core of a 2022 Intel Alder Lake hybrid chip. Each was built with gcc 16.2.1 and clang 23.1.3 both in C++23 mode, for generic x86-64. I used the "viral template" approach above as the control, and compared each approach against both a trivial serialiser call and a slightly more realistic 500ns serialisation call. Each measurement is the median of 12 passes, each of which is the median of 31 rounds, measuring userspace hardware cycle counters pinned to one core. LTO builds modelled a production run, so the mock was never constructed.

Despite all this, the measurements in here still derive from a synthetic microbenchmark. They are indicative of the truth but you should profile your own real code on your own build settings before taking these as gospel. I ran 512 call sites to stand in for scale but that is still an approximation.

## Virtual Function Calls

The language's own mechanism for one interface and multiple implementations. Implementation of this one is trivial, with one wrinkle. The member functions of our publisher are function templates, and these can't be made virtual. Fortunately our implementation has a way out: actually sending data to the wire only cares about raw bytes, not some abstract type within C++. Our entire setup can now look like:

```cpp
class WireBase {
    public:
    virtual void send(std::string_view topic, std::byte* buf, std::size_t size) = 0;

    virtual ~WireBase() = default;
};

class RealWire : public WireBase {
    public:
    void send(std::string_view topic, std::byte* buf, std::size_t size) override {
        // Full wire implementation
    }
};

class MockWire : public WireBase {
    public:
    void send(std::string_view topic, std::byte* buf, std::size_t size) override {
        // Whatever your tests need
    }
};

class Publisher{
    std::unique_ptr<WireBase> wire_;

    public:
    template<typename MessageType>
    void send(std::string_view topic, MessageType message){
        std::byte buf[MSG_BUFFER_SIZE];
        auto size = serialise(message, buf, std::size(buf));
        wire_->send(topic, buf, size);
    }
    //...
};
```

Nice and simple. You pass an appropriate pointer to the real thing for your production code and to the mock in testing.

Each virtual call must, in principle, result in a load, a vtable lookup, and then an indirect call. This is a necessary evil for many design patterns, but this one is an exception. After we construct our publisher, the ultimate derived type never changes. The question then becomes whether there is a way to inform the compiler of this and let it optimise down to a direct call every time.

Let's assume that you, like me, are not an expert at manipulating the compiler's optimiser. You might have a vague idea about how the compiler needs to be able to prove certain things in order to make certain optimisations. In this case we want to try to "prove" to the compiler that the value of that pointer does not change after initialisation and will always point to the same derived type. Perhaps we also want to try to "prove" to the compiler that the derived type it sees is the final link in the inheritance chain and that there is not actually a more derived type waiting to be discovered. So, we construct something a bit more like this:

```cpp
class RealWire final : public WireBase { ... };

class Publisher{
    const std::unique_ptr<WireBase> wire_;

    public:
    template<typename MessageType>
    void send(std::string_view topic, MessageType message){ ... }
};
```

You might also have ideas in your mind about the branch predictor noticing that each call ends up in the same function and so preemptively fetching the final concrete function which we call every time rather than paying the cost of a full virtual dispatch. Is this reliably true?

**512 call sites, trivial serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 12 / 8 / 9 | 13 / 7 / 7 | 12 / 7 / 7 | 9 / 8 / 6 | 66 / 48 / 85 |
| Virtual | +6.2 / +2.7 / +7.3 | +0.1 / +0.1 / +0.1 | +1.2 / +4.8 / +6.8 | +4.6 / -0.5 / +2.0 | +62.1 / +38.6 / +54.8 |
| Virtual, `const` + `final` | +6.2 / +2.7 / +7.6 | +0.1 / 0.0 / +0.1 | +2.7 / +4.9 / +7.0 | +3.5 / -0.5 / +2.0 | +82.9 / +38.5 / +52.9 |

**512 call sites, 500ns serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 2148 / 2142 / 1609 | 2112 / 2118 / 1588 | 2147 / 2146 / 1610 | 2118 / 2119 / 1580 | 2194 / 2122 / 2236 |
| Virtual | +8.1 / +3.3 / +19.7 | +10.4 / +2.5 / -0.3 | +7.5 / +6.9 / +21.2 | +10.2 / +6.8 / +6.3 | +84.8† / +46.3 / -90.0† |
| Virtual, `const` + `final` | +7.2 / +3.2 / +20.0 | +9.4 / +2.4 / -0.5 | +9.4 / +7.1 / +23.0 | +9.1 / +6.5 / +6.2 | +109.3† / +48.0 / -40.1† |

† Noisy: the spread across passes is over 5 cycles, so treat this figure as unreliable.

The first thing we notice is that our naive attempts to help the compiler do nothing. Making the pointer `const` and marking the wire class `final` generated identical assembly, and the small differences in the readings are just code placement and noise. We also see that speculative devirtualisation under gcc's LTO doesn't seem to help, as it still costs ~5 extra cycles on our cores.

To correct one of our naive sentences earlier, the branch predictor works a little differently from our speculation. While it does preemptively fetch the final function on our concrete wire object, it doesn't mean we can elide the full virtual machinery. We still pay for the dispatch and the preemptive guess is compared against the real result. The dispatch we performed caused essentially no mispredictions during the run.

Overall though, the key thing to note is that compared to the cost of a realistic serialiser the cost of the erasure from the dispatch is still tiny, around two orders of magnitude smaller than the cost of serialisation.

## The `std::any` trick

This problem of outwardly storing some unknown type in a non-template outer wrapper class is not new, and indeed the standard library contains `std::any`, a type to do exactly this. We likely don't want to use `std::any` outright because we know the complete set of possible types which our `Publisher` will use at compile time and `std::any`'s interface assumes that we could pass it any arbitrary type, but what if we examine the machinery of this type erasure to see if we can exploit it here?

Implementations of `std::any` typically "smuggle" the type information into a pointer to a function which knows the type on which it is operating. So to demonstrate this smuggling, an unfinished skeleton might look like:

```cpp
class any{
    template<typename StoredT>
    struct manager{
        static void manage(void* v_ptr){
            StoredT* ptr = static_cast<StoredT*>(v_ptr); //Voilà, a correctly typed pointer
            //And from here we can manipulate the instance
        }
    };
    using ManagerType = void(*)(void*); //All void* so no need to name T

    //And then we store them
    StorageType storage_; //How it's stored is irrelevant to this example
    ManagerType manager_;

    public:
    template<typename T>
    explicit any(T&& value) : storage_{std::forward<T>(value)}, manager_{manager<std::remove_cvref_t<T>>::manage} {} //Name T on construction only

};
```

From here we have a class which is outwardly not a template but which can get a handle on an instance of any type through a single indirect call. So long as we keep a tight hold on how the class manipulates its `void*` members, we can guarantee there's no UB from aliasing the incorrect type (and what else is encapsulation for?).

How do we manipulate the instance? If we want to be space-efficient, we can also pass some op code to the function to instruct it what to do with the instance:

```cpp
class Publisher{
    enum class OpCode{
        destroy,
        send
    };
    template<typename T>
    struct manager{
        static void manage(void* v_ptr, OpCode op, std::string_view topic, std::byte* buf, std::size_t size){
            T* ptr = static_cast<T*>(v_ptr);
            switch(op){
                case OpCode::destroy:
                    ptr->~T();
                    break;
                case OpCode::send:
                    ptr->send(topic, buf, size);
                    break;
            }
        }
    };
    //...
};
```

This doesn't scale. While a single function and op code can work well in the `std::any` case for a small list of generic operations, as soon as we have to add more bespoke program logic, our parameter list balloons and not all parameters may be used.


Since we already know what our class interface is, we can instead sacrifice some space and bring us to a single indirect call:

```cpp
class Publisher{
    template<typename T>
    struct manager{
        static void destroy(void* v_ptr){
            T* ptr = static_cast<T*>(v_ptr);
            ptr->~T();
        }
        static void send(void* v_ptr, std::string_view topic, std::byte* buf, std::size_t size){
            T* ptr = static_cast<T*>(v_ptr);
            ptr->send(topic, buf, size);
        }
        //...
    };

    StorageType wire_;
    void(*fptr_destroy_)(void*);
    void(*fptr_send_)(void*, std::string_view, std::byte*, std::size_t);

    public:
    template<WireType W>
    explicit Publisher(W&& wire) : wire_{std::forward<W>(wire)}, fptr_destroy_{manager<std::remove_cvref_t<W>>::destroy}, fptr_send_{manager<std::remove_cvref_t<W>>::send} {}

    template<typename MessageType>
    void send(std::string_view topic, MessageType message){
        std::byte buf[MSG_BUFFER_SIZE];
        auto size = serialise(message, buf, std::size(buf));
        fptr_send_(wire_.get(), topic, buf, size);
    }
};
```

Through some pretty nasty duplication and some gnarly code (who doesn't love function pointer declaration syntax?) you can reduce the overhead you're working with down to an indirect call plus the cost of retrieving the wire instance. If we mirror the traditional way in which `std::any` stores its objects, this will largely be loading a `void*` to an object in an SOO buffer or the heap.

**512 call sites, trivial serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 12 / 8 / 9 | 13 / 7 / 7 | 12 / 7 / 7 | 9 / 8 / 6 | 66 / 48 / 85 |
| `any`-style, op code | +7.6 / +5.4 / +9.5 | +4.0 / +3.5 / +2.9 | +5.9 / +5.6 / +10.0 | +4.0 / -0.5 / +2.9 | +17.6 / +18.5 / +16.8 |
| `any`-style, pointer per op | +5.5 / +3.6 / +6.8 | +1.8 / +3.1 / +1.9 | +6.2 / +5.3 / +10.0 | +3.5 / -0.5 / +2.9 | +34.8 / +16.9 / +28.9 |
| Function pointer table | +7.0 / +4.4 / +9.3 | +1.9 / +3.1 / +2.2 | +6.7 / +2.3 / +7.6 | +3.6 / -0.5 / +3.3 | +32.1 / +25.1 / +31.9 |

**512 call sites, 500ns serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 2148 / 2142 / 1609 | 2112 / 2118 / 1588 | 2147 / 2146 / 1610 | 2118 / 2119 / 1580 | 2194 / 2122 / 2236 |
| `any`-style, op code | +8.0 / +5.6 / +20.6 | +4.7 / +4.4 / +7.3 | +7.2 / +5.2 / +19.6 | +8.8 / +5.9 / +4.1 | +27.9 / +19.8 / +53.5† |
| `any`-style, pointer per op | +5.2 / +4.0 / +17.8 | +8.0 / +1.9 / +7.2 | +5.7 / +5.6 / +19.6 | +9.3 / +6.4 / +5.8 | +46.3† / +18.7 / -29.1† |
| Function pointer table | +7.3 / +5.2 / +20.9 | +6.0 / +2.3 / +7.9 | +5.0 / +3.7 / +17.8 | +9.8 / +6.9 / +6.3 | +54.3 / +31.2 / -24.9† |

† Noisy: the spread across passes is over 5 cycles, so treat this figure as unreliable.

These tables are much simpler. In optimised builds, all of this comes out to about the same as `virtual` dispatch, which is not surprising since this is a stone's throw away from implementing our own vtable. Other than that, there's not a lot to see here - LTO doesn't help because the compiler can't see through function pointers stored at runtime; and the difference between the op-code switch and direct function pointer storage is tiny.


## Storing a Variant

Since it seems that reading through function pointers puts a ceiling on our optimisation, what if we instead just provide the set of types directly in our code:

```cpp
class Publisher{
    std::variant<RealWire, MockWire> wire_;

    public:
    template<WireType W>
    explicit Publisher(W&& wire) : wire_{std::forward<W>(wire)} {}

    template<typename MessageType>
    void send(std::string_view topic, MessageType message){
        std::byte buf[MSG_BUFFER_SIZE];
        auto size = serialise(message, buf, std::size(buf));
        std::visit(Overload{
            [&](RealWire& wire){wire.send(topic, buf, size);},
            [&](MockWire& wire){wire.send(topic, buf, size);}
        }, wire_);
    }
};
```

Where `Overload` uses the [overload pattern](https://www.modernescpp.com/index.php/visiting-a-std-variant-with-the-overload-pattern/) to combine things into a clean(ish) interface. Under the hood we might assume that this isn't too far away from our virtual calls - you still load, do a table lookup, then dispatch an indirect call (with extra checks that the variant isn't empty first); but unlike virtual functions all possible types are known at compile time and so the internal table can be statically constructed.

Again, we think we can do better. We assume that a visit to a variant is quite expensive, since it involves matching down based on the callable, so we try to fix it. Rather than visiting on every call, we instead cache what we know will always be stored in the variant:

```cpp
class Publisher{
    std::variant<RealWire, MockWire> impl_;
    RealWire* real_{nullptr};
    MockWire* mock_{nullptr};

    public:
    // Todo: Finagle to move/perfect-forward before shipping this in prod
    explicit Publisher(RealWire const& wire) : impl_{wire}, real_{&std::get<RealWire>(impl_)} {}
    explicit Publisher(MockWire const& wire) : impl_{wire}, mock_{&std::get<MockWire>(impl_)} {}

    template<typename MessageType>
    void send(std::string_view topic, MessageType message){
        std::byte buf[MSG_BUFFER_SIZE];
        auto size = serialise(message, buf, std::size(buf));
        if(real_) [[likely]] {
            real_->send(topic, buf, size);
        }
        else{
            mock_->send(topic, buf, size);
        }
    }
};
```

Ever since you read the cppref page for the `[[likely]]` attribute you've been dreaming of finding a suitable place to use it, and what could be more suitable than instructing the compiler to prioritise assuming that the production configuration of your class is the one in use?

This design also introduces a classic C++ bug of its own. Our pointers point to the `std::variant` inside the class, so the default copy and move semantics of the class will mean those pointers can dangle. This route requires manually specifying your copy and move special member functions to do the right thing, or deleting them entirely.

**512 call sites, trivial serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 12 / 8 / 9 | 13 / 7 / 7 | 12 / 7 / 7 | 9 / 8 / 6 | 66 / 48 / 85 |
| Variant, `std::visit` | +7.9 / +6.2 / +11.6 | +5.8 / +2.7 / +4.5 | +0.6 / +3.9 / +3.8 | 0.0 / 0.0 / 0.0 | +669.4 / +307.0 / +475.7 |
| Variant, cached pointer + `[[likely]]` | +8.8 / +3.5 / +8.3 | +0.2 / +0.2 / +0.6 | +6.6 / +3.0 / +7.5 | -0.1 / -1.1 / +1.3 | +14.9 / +4.8 / +19.7 |

**512 call sites, 500ns serialiser.** Extra cycles per call over the control (control row: its own cycles per call), as Zen 2 / Golden Cove / Gracemont.

| Technique | GCC -O2 | Clang -O2 | GCC LTO | Clang LTO | GCC -O0 |
|---|---:|---:|---:|---:|---:|
| Template (control) | 2148 / 2142 / 1609 | 2112 / 2118 / 1588 | 2147 / 2146 / 1610 | 2118 / 2119 / 1580 | 2194 / 2122 / 2236 |
| Variant, `std::visit` | +11.9 / +8.3 / +28.2 | +9.6 / +4.0 / +0.7 | +4.8 / +2.6 / +14.7 | +1.2 / -0.1 / -0.1 | +653.9† / +353.1 / +357.0† |
| Variant, cached pointer + `[[likely]]` | +12.6 / +4.4 / +23.0 | +6.7 / +1.0 / -1.3 | +8.1 / +3.8 / +21.8 | +3.7 / +2.2 / +0.5 | +28.2† / +5.4 / +66.1† |

† Noisy: the spread across passes is over 5 cycles, so treat this figure as unreliable.

These tables defy a few of our expectations. With optimisations enabled, a variant visit simply becomes a compare on the index and a direct call. Examining the generated code also shows that libstdc++ elides the valueless checks entirely because it knows our particular alternatives can never be valueless. Despite this, gcc without LTO is the weakest optimisation path for variant visits. What's really interesting however is that on clang with LTO, the visit costs nothing.

Our own naive pointer caching technique is validated for unoptimised builds - a plain visit costs in the order of 400 cycles per call, whereas the cached pointers cost in the order of 10. Once we turn on the optimiser, this benefit gets much more questionable. It's nearly free on clang, on gcc it's no better than our `virtual` calls, and on gcc LTO on Zen 2 it's about six cycles worse than the plain visit it is supposed to optimise.

Ultimately, the data shows that under some circumstances, the variant approaches are the only ones which are clearly better than `virtual` dispatch; but this is not universal and it is fractionally worse under some build configurations. As before, our attempts to help the compiler don't reliably translate into improving the performance of our code.


## Conclusion

The consistent pattern throughout is that trying to engineer clever tricks to help the compiler usually doesn't translate to real results. In optimised builds, they usually came out no better than their base technique. But real information can do work. Clang LTO on `std::variant` allowed our type erasure to be free, because a variant describes a closed set of types and because we are not doing pointer tricks, LTO can inline directly. In any case, most variations of type erasure were within a percent or two in cost of a single surrounding operation. Taking the viral template route and making your code that much harder to read and maintain might only be saving you 5 cycles in 2000. To distil this down to some key points:

* **Don't** assume that operations like type erasure which are inherently not zero-cost will make a significant performance difference to your program.
* **Do** have faith in your compiler's own optimiser, and be aware of how large the performance costs you're talking about are in the context of the rest of your code.
* **Do** run your own profiles and investigations under your own build settings, as the performance cost can (obviously) vary.
* **Don't** judge performance on unoptimised builds. These can be orders of magnitude different from optimised ones.

I also want to stress again that the measurements taken in this post are a microbenchmark of synthetic code on two machines. There's every chance that at scale and on other architectures the numbers are very different. Or rather, the message here is not that variants are always better than `virtual` functions, it's that your compiler's optimiser is often smart enough to mean that you can afford to pay for more ergonomic code.