---
date: '2026-12-04T21:30:27Z'
draft: false
title: 'Trip Report: The Contracts Conclave'
summary: "How C++26 got a new DIS"
tags: []
ShowToc: true
---

I was fortunate enough to attend the Búzios meeting of the C++ Standards Committee. What was originally planned to be a fairly normal meeting to work on C++29 was suddenly restructured to handle the unprecedented situation of the failed C++26 ballot.

To clarify the situation, it is best to explain the way the committee is structured and describe how we got to where we are today. What we commonly call the C++ Standards Committee has a full designation of ISO/IEC JTC1/SC22/WG21. That's the ISO/IEC Joint Technical Committee 1 (Information and Communications Technology), Subcommittee 22 (Programming Languages), Working Group 21 (C++). When we throw around the term "the standards committee" we usually refer to WG21.

As the name suggests, WG21 is a *working group* - a collection of technical experts whose responsibility is to provide a recommendation to their parent subcommittee and formally it is SC22 who owns the C++ standard document. ISO comprises a collection of National Bodies (NBs) - individual standards organisations for a particular country - and members of WG21 are typically delegates sent by their National Body. In Croydon in March 2026, WG21 voted to take their current Working Draft for the C++26 standard, convert it to a Draft International Standard (DIS), and provide it to SC22 for circulation among the National Bodies. The National Bodies were then given the opportunity to vote on the draft and it is fundamentally their vote which determines whether the document is converted into an International Standard (IS). The purpose of WG21 is advisory and intended to produce documents which it believes will pass NB votes. In the case of C++26 (formally Edition 8 of ISO 14882), the threshold to pass the NB ballot was not met, and so C++26 failed to reach consensus for standardisation. A vote against the DIS requires a comment, and as the comments were collected and collated it became clear that one feature seems to have tipped the scales on the votes: contracts ([P2900](https://wg21.link/P2900)).

## Contracts: A Context

For those unaware, contracts are an assertion mechanism which allows formal preconditions, postconditions, and assertions to be listed in your source code; the former two at the declaration level. For example, a function which uses contracts might look like:

```cpp
template<typename T>
managed_ptr<T> adopt_ptr(T* raw_resource) pre(raw_resource != nullptr) post(r: r != nullptr);
```

To signify that the function has a *precondition* that the passed in `raw_resource` pointer is not null, and a *postcondition* that the `managed_ptr<T>` the function returns is not null; and these checks are evaluated immediately before and immediately after the function body respectively. There are four predetermined semantics which determine how these are evaluated, from contracts not being checked at all, all the way up to any violation immediately terminating the program. There is also a user-customisable violation handler function for user-defined behaviour. The default behaviour is for a contract violation to print a diagnostic message and then terminate.

Contracts were voted into the C++26 Working Draft at the Hagenberg meeting in February 2025, after approval from the various WG21 subgroups, with 100 votes in favour, 14 opposed, and 12 abstentions. They remained in the Working Draft (with some later modification), and at the Croydon meeting in March 2026, the committee voted to draw up a DIS from the Working Draft, including contracts, for circulation among the National Bodies, with 114 in favour, 12 opposed, and 3 abstaining.

However, some members of the committee maintained that this was a mistake and that contracts as designed in P2900 should not be in the standard. Consequently, when the vote went to the National Bodies (who are themselves typically made up of the experts who attend WG21 meetings), sufficient numbers voted against the C++26 DIS, or abstained, for the vote to fail to meet ISO's requirements.

To round out the context section, I will do my best to summarise the arguments for or against contracts in a form which gives fair representation without ballooning this blog post to encompass every argument made for or against since contracts were first proposed in 2004. Feel free to comment if I've missed something important and I'll issue errata as needed.

### The Case for Contracts

The contracts proposal is the result of several years' work by SG21 - a subgroup of WG21, consisting of domain experts in the field. Before SG21 was formed, contracts had been under design development for over a decade. Its authors claim that its design is a suitable MVP which answers all the design requirements while leaving the right doors open for extensions in future C++ standards. Indeed the authors of P2900 are actively working on extensions to add to C++29, some of which have already been approved for the C++29 Working Draft. They also point out that P2900 has a long history of having concerns raised, WG21 discussing these concerns at length, and still voting to maintain contracts in the P2900 design. To give one example direct from the [paper tracker](https://github.com/cplusplus/papers/issues/1648) (which lists all polls a paper undergoes), this is the result of discussions of contracts in EWG at the Hagenberg meeting:

> Poll: P2900: remove constification.
>
> | SF | F | N | A  | SA |
> |----|---|---|----|----|
> | 9  | 7 | 6 | 37 | 14 |
>
> Consensus against.
>
> Poll: P2900: unconditionally unwind exceptions when they leave predicate evaluation.
>
> | SF | F  | N  | A  | SA |
> |----|----|----|----|----|
> | 12 | 18 | 11 | 15 | 7  |
>
> No consensus for change.
>
> Poll: P2900: reduce the amount of Undefined Behavior in contracts.
>
> | SF | F | N | A  | SA |
> |----|---|---|----|----|
> | 9  | 7 | 9 | 22 | 19 |
>
> Consensus against.
>
> Poll: P2900: add ODR to contracts.
>
> | SF | F | N  | A  | SA |
> |----|---|----|----|----|
> | 6  | 5 | 10 | 25 | 17 |
>
> Consensus against.
>
> Poll: P2900: disallow pre/post contracts on virtual functions entirely.
>
> | SF | F  | N  | A  | SA |
> |----|----|----|----|----|
> | 20 | 24 | 13 | 14 | 2  |
>
> Consensus in favor.
>
> Poll: P2900: remove P2900 from CWG’s consideration for C++26, find a different ship vehicle.
>
> | SF | F | N | A  | SA |
> |----|---|---|----|----|
> | 9  | 8 | 3 | 19 | 41 |
>
> Consensus against.

Concerns which have been raised have been repeatedly discussed and addressed, and WG21 as a whole consistently voted to keep contracts in C++26 by a wide margin.

Opponents of contracts claim that there is more to consensus than simply majority of the committee, that discussion is still ongoing and therefore the product is not sufficiently mature for an International Standard, that the proposed MVP does not approach the problem in the correct way, and that WG21 should seek broader and more correct consensus on an improved design.

### The Case Against Contracts

The position against contracts is perhaps best summarised in [P4334](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4334r0.pdf), which argues that contracts are unimplemented, untried at scale, difficult to implement, difficult to teach, and more complicated than necessary. There are claims that contracts do not increase safety by guaranteeing that undefined behaviour will not be exercised, and that contracts as proposed are incomplete.

Opponents of contracts worry that the feature is being touted as a solution to safety issues, when it neither comes with the kind of safety guarantees that a UB-free language subset does, nor is a contract assertion strictly guaranteed to be checked or enforced. This leads to scenarios where a developer might have misconfigured their test harness, run builds on code with contracts, and get tests that pass because contracts weren't checked. Others object that contracts insert many special cases into the language, such as constification - the mechanism by which objects are implicitly made `const` inside of a contract assertion - and what effect that might have on overload resolution. Some draw a comparison to lambdas, which while undoubtedly useful, were specified in such a way that they cause confusing bugs and specification issues even to this day. Proponents of competing designs also note that in C++26 it is possible for your assertions themselves to contain UB, and so their functionality as UB-prevention is limited.

Supporters of contracts argue that what is in C++26 is a minimal viable product, intended to be extended in future standards. They claim that implementers have reported minimal difficulty in implementing contracts and that indeed gcc 16 has shipped with a contracts implementation. They personally consider contracts easy to teach and in line with the consensus and requirements imposed on every new language feature.

## The Conclave

When the DIS vote failed, the WG21 convenorship team announced that the Búzios meeting would be reprioritised to resolve the matter of C++26 before any C++29 work would be done. The opening plenary, which is typically a brief administrative session on Monday morning to introduce the host and approve the agenda, was instead extended to cover all of Monday and Tuesday and dedicated to resolving the issue of the failed DIS ballot. The entire committee would be sequestered in the room to discuss, deliberate, and plan the solution with no other work going on alongside.

ISO rules give WG21 four options:

* Republish the same DIS for another National Body ballot.
* Publish a modified DIS for National Body ballot.
* Publish a technical specification instead of an IS.
* Cancel C++26.

Republishing the same DIS with no modifications was seen as tantamount to cancellation, since the document had already been shot down once in its current form and there had been no particular indication that the National Bodies had since changed their minds. The convenorship team also advised us that if we failed to reach an answer in time, the only default position they could take would be to cancel the project and leave the world without C++26. After some initial discussion, three "quick fire" options were presented, intended as a temperature gauge on the best way to resolve the deadlock:

**Option A: Publish a DIS without Contracts**

On the face of it, this is perhaps the simplest answer to get *something* across the line for C++26. Contracts are causing contention among the National Bodies, so we remove contracts and move on. However, this would cut against many years of research by WG21's technical experts on the best possible solution in this space; their repeated clear consensus in favour of contracts; and remove a language feature designed to validate program correctness. There was some concern in the room that some of the published arguments against contracts were based on incorrect or outdated information, and that what the objecting comments wanted out of contracts was not in line with the design philosophy surrounding them from the beginning (hence the disconnect). Given that a majority of NBs still voted to approve the C++26 DIS with contracts, it was unclear if removing contracts would result in a net gain of yes votes on the DIS.

It was also pointed out that implementations are already working on and plan to ship some form of contracts anyway. gcc 16 ships with a contracts implementation and has done so for six months. Removing contracts at this late stage would introduce a large divergence between what the standard says and what your compiler will actually give you, and that can undermine the purpose of having a standard in the first place. Additionally, standard library hardening, a very popular C++26 feature, is built on contracts and requires their ability to be observable checkpoints to function, which in turn means that removing contracts outright would require that hardening receive a significant rework in a very short time frame.

**Option B: Publish C++26 as a TS instead of an IS**

A TS, or a Technical Specification, is a particular kind of ISO document which is not a standard in and of itself and is instead typically used alongside the development of a standard in order to gather information about a particular direction. It is a kind of soft standard - a document which describes the full specification, which implementers can then go and implement, and which allows people testing the feature to be reasonably sure that they are testing something which is consistent with both the other implementations and what ends up in the final standard. C++ has a good history of TS success stories: coroutines, concepts, and modules were all in TSs before being folded into the standard.

However, this option would still mean that *all* of C++26 would become a TS, not just contracts. And this had one unfortunate caveat. ISO only allows one current document for a given project, and indeed when each new C++ edition is published the previous one is retracted. If WG21 chose Option B, then the new TS would replace the current C++23 IS; and while your compiler would continue to accept `-std=c++23`, there would formally be no current ISO C++ standard. By the letter of the law, every single part of C++ would be considered experimental. And while the community would most likely self-regulate and quietly accept the feature set of C++26, some regulated industries require there to be an IS for the technology which they use, and so would have trouble continuing to use C++. Any benefit offered by the compromise of a TS would be quickly outweighed by the damage it would do to the credibility and viability of C++ as a whole.

**Option C: Cancel C++26**

The sledgehammer answer. The WG21 Convenor would instruct SC22 that Edition 8 of ISO 14882 (known to us mortals as C++26) is cancelled. C++23 would remain the current C++ IS, and the committee would continue working on C++29 as the next major revision of C++. While this is certainly undesirable, it gives the committee two years to refine and improve what's in C++26 in order to gain consensus, rather than one week.

The committee debated both the technical and procedural merits of each, as every option on the table was an unprecedented answer to an unprecedented situation. Ultimately each option was polled:

> Poll: After address non-contracts comments, we want to pursue:
>
> a) A DIS without Contracts.
>
> | F | N | A |
> |---|---|---|
> | 66 | 9 | 92 |
>
> Result: Not consensus
>
> b) current DIS draft as a TS
>
> | F | N | A |
> |---|---|---|
> | 17 | 19 | 126 |
>
> Result: Consensus against
>
> c) cancel Edition 8 (C++26)
>
> | F | N | A |
> |---|---|---|
> | 80 | 29 | 54 |
>
> Result: Not consensus

With the quick fire options to resolve the deadlock exhausted, this left the committee looking to build a new DIS with modifications to contracts before time ran out.

## Resolving NB Comments

At this point, the evolutionary groups met to go through the comments left by NBs who voted against the original DIS in order to resolve them in a way which would increase consensus.

### Always-Terminating Contracts

In the DIS, the actual behaviour of a violated contract assertion is between you and your build system. This was an intentional part of the design - the idea is that a contract assertion describes the plain language contract and decouples it from what your program does when a contract is violated. So your contracts can exist just for human reading, cause program termination, be customised to throw exceptions (whether this is a good idea is another matter), or logged and continued-from; and the same contracts in the same source code can have different results in different builds or for different users. But one NB had raised a comment requesting a special kind of contract which is guaranteed to terminate when violated regardless of build settings.

This had been raised previously during the Committee Draft (CD) ballot phase (the previous stage of the process where the committee solicits NB comments while drafting a DIS), and while EWG had dedicated several telecons to discussing this possibility, they failed to reach consensus. This was primarily out of concern on the above design philosophy and the syntax, which was proposed as `pre!(condition)`. Since then, [P3400](https://wg21.link/P3400) was written as a proposed C++29 extension to contracts. It adds labels - a mechanism to group contracts together so that different sets of contract assertions can have different behaviours when violated. To borrow an example from the paper:

```cpp
int* binary_search(int *begin, int *end, int val)
  pre<opt>(nullptr != begin &&
           nullptr != end)       // fast check, almost always on
  pre<audit>(std::is_sorted(begin,end));  // slow check, breaks complexity
```

With this feature, you could tell your build system to give differing semantics and differing violation behaviours to `opt` contracts and `audit` contracts; including choosing not to evaluate slow contract checks at all in most builds.

While it is far too late in the process to adopt P3400 outright, it gives us a path forward for always-terminating contracts. The committee can adopt as small a slice of it as possible, guaranteeing that whatever is chosen is forward compatible with planned C++29 extensions, and use it to solve the problem of syntax. A magic object could be added to the namespace which labels are intended to be placed in future, leading to [P4451](https://isocpp.org/files/papers/P4451R0.pdf) and code such as:

```cpp
void must_NEVER_be_null(void* ptr) pre<std::contracts::controls::enforced>(ptr != nullptr);
```

The full spelling may seem clunky, however this is the price paid for forward compatibility. P3400 proposes special lookup rules which would shorten that spelling for a full labels proposal, but changing name lookup was above and beyond the scope of resolving the NB comment and so was deferred for discussion in the C++29 cycle. P4451 was forwarded to the new DIS and C++29 Working Draft as a resolution to this comment.

### Reflection of Using Declarations

In the original C++26 DIS, there was no way to reflect on a using declaration (i.e. reflecting on `foo` as introduced into scope by `using NS::foo`). There were a number of reasons for this - a using declaration does not introduce a new entity on which to reflect, and this can lead to potentially confusing results. For example, consider:

```cpp
namespace NS {
  using ONS::my_object;
}

static_assert(parent_of(^^NS::my_object) == ^^NS); // Should this hold?
static_assert(^^NS::my_object == ^^ONS::my_object); // What about this?
```

The original design intention for reflection is that the comparison of objects of type `std::meta::info` be a very strong identity comparison, in which two `info` comparing equal meant that they unambiguously referred to the same object or entity. Reflecting on using declarations introduces design tradeoffs here - the above assertions may not behave as you would naively expect if that comparison is to be maintained. The proposed solution to using declarations in [P3687](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3687r1.html) was not deemed mature enough to be added in C++26 and the scope of the problem space seemed small enough that the problem could wait until C++29. As such, reflecting on a using declaration was left ill-formed until a fuller solution could be devised.

However, one NB comment pointed out that this problem is larger than anticipated. The gcc implementation of the standard library module uses code of this approximate structure:

```cpp
export namespace std {
  using std::string;
}
```

Now, if the string header was added to your TU by `#include <string>`, then reflecting on it via `^^std::string` is well-formed and behaves as expected. But if it was added via `import std;`, then `^^std::string` reflects on a using declaration and is therefore ill-formed. There are workarounds to get around this, for example `^^typename std::string` works everywhere, but it is unergonomic and a little arcane.

Some of the reflection authors then presented a minimal solution to this problem in the form of [P4466](https://isocpp.org/files/papers/P4466R0.html). This proposes that given code of this structure

```cpp
namespace N {
  using Q::x;
}
```

Reflecting via `^^N::x` is well-formed and behaves as expected if `N::x` was already well-formed and names the existing object without a using declaration. This resolves the issue with `import std;` and also flattens inline and unnamed namespaces. It provides a solution which resolves the existing problems while not precluding further work to reflect on using declarations, and was added to the new DIS and the C++29 Working Draft.

### Expanded Classes as Template Arguments

Another NB comment pointed out that the new reflection functions usually return `std::string_view` and `std::span` over strings and ranges of elements, and that as these types are not structural, the results of these functions cannot be used as template arguments. It also means that `std::meta::define_static_array` can only form arrays of structural types as it internally promotes them to template arguments. Extending which types can be used as template arguments is an existing area of interest for C++29, and there are already several proposals which explore the space ([P4414](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4414r0.html), [P4340](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4340r0.html), [P4442](https://isocpp.org/files/papers/D4442R0.html), [P4484](https://isocpp.org/files/papers/D4484R0.html)); however, it was deemed worthwhile to take some action now. After discussion of all the options, EWG adopted [P3861](https://wg21.link/P3861), which takes the pragmatic minimal approach and instead requires that standard library types `std::string_view`, `std::span`, `std::tuple`, `std::optional`, and `std::variant` become structural and so can be used as template arguments.

This still expands the scope of user-defined classes as template arguments. Given `template<std::string_view str>`, any user-defined type which is implicitly convertible to `std::string_view` can be used as an argument to that template. String literals still require today's trick of a static string implementation before `f<"foo">` to compile.

### Fixing Allocation of `std::execution::task`

Another NB comment raised was that `std::execution::task` was not clear on which allocator it would use under all circumstances; and this was deemed unacceptable on platforms where allocation must be tightly controlled. The NB comment pointed to a location in the wording where neither the allocator owned by the task object nor the environment's default allocator were required to be used, which was a cause for concern. The library groups therefore forwarded [P4453R1](https://wg21.link/P4453R1) to the new DIS and C++29 Working Draft in order to clarify that it should use the environment's allocator in this case.

## Wrapping Up

After these comments had been addressed, and much discussion on other topics which would not fit into this blog post had been had, representatives from several NBs stated that their concerns had been resolved and that they were happy with the changes. The committee then held another all-hands plenary session to vote on the changes and approve the new Draft International Standard:

> Appoint a review committee composed of Daniel Krügler, Jonathan Wakely, Neelofer Banglawala, and Shafik Yaghmour to review the correctness of the revised DIS as modified by the polls approved at this meeting, and direct the Convener to transmit the revised document for DIS ballot
>
> | For | Against | Abstain |
> |-----|---------|---------|
> | 111 |    9    |    8    |
>
> Result: Consensus

The new document now goes to SC22 as the official WG21 recommendation, and, at their discretion, may be circulated to the National Bodies for ballot. If this ballot succeeds then C++26 is approved. If it fails, we are back where this week started.

Alongside all the work on C++26, the wording groups had found some time to process and forward a few papers in their C++29 queues. I won't list all of them here, but a few personal highlights:

**[P2952](https://wg21.link/P2952) Deduced Return Types for Defaulted Operator Functions**

This is actually one of my own papers, and allows you to use the `auto` family of return types on defaulted functions. If you so desire, C++29 lets you spell your assignment operator as `auto& operator=(const S&) = default;`.

**[P0085](https://wg21.link/P0085) Oo... adding a coherent character sequence to begin octal-literals**

This paper changes the octal literal prefix from `0` to `0o`, and deprecates all non-zero octal literals. No longer will the literal `0147` have a value of `103`, and instead you must explicitly opt into octal literals with a much more visible `0o147`.

**[P3568](https://wg21.link/P3568) `break label;` and `continue label;`**

A convenience feature mirroring C23 which allows labels to apply to loops and for `break` and `continue` to name which loop they affect, to use the paper's example:

```cpp
outer: while (true) {
    inner: while (true) {
        break outer; // breaks enclosing outer while loop
    }
}
```

Around this point, the projector in the plenary room let off some fireworks to celebrate a job well done. After the fire had been put out and the projector turned back on, we concluded the meeting and all went our separate ways. This was a committee meeting like no other - there were certainly some very strong opinions on both sides of the fence on contracts. However, through extensive technical discussion, the arguments were all heard, proposals were raised and considered, and ultimately compromise and consensus was reached. It remains to be seen whether the new DIS will be approved by the National Bodies, but several delegates I spoke to were quietly optimistic.