---
layout: article
title: "☑️ Good Follow Ups: The art of making promises"
date: 2026-12-28
description: "How to make your promises be meaningful, but keeping track of follow ups"
---
*TL;DR*: Even with the best of intentions, follow ups are easily lost in fast paced environments. TODOs in the codebase are a natural tool to help, but they are often underutilized, and written in a way that makes them easy to miss and misunderstand. This is a guide on how to write better ones!

I’ve only ever wanted two things from my career:

- That my teammates trust me, and consider me reliable
- That the tools and process I build make me unnecessary

I still haven’t figured out the second one (but AI is doing that anyway).

Now onto the first one: To me, reliability means doing everything I say I will. One way to do that, is to write my TODOs as if all readers are bloodthirsty perfectionists that know where I live. This allows me to communicate exactly what needs to be done to either my future self (so I don’t have to remember!), or to someone else (in case I get hit by the proverbial bus).

Here’s a real example I’ve seen in the wild:

```
class Box
 
  index [[:user, 1], [:type, 1]], index_alias: :user_type
 
  query(
      :by_user_and_type,
      props: [:user, :token],
      index: :user_type,
      # TODO(someone) this can be removed after this lands in `main`
      index_hint_status: IndexHintStatus::INDEX_BUILD_PENDING
    )
end
```

There are a few things that can be improved in the example above, especially thanks to some tools we've built at Stripe (ones that I've built myself and/or greatly improved):

```
class Box
 
  index [[:user, 1], [:type, 1]], index_alias: :user_type
 
  query(
      :by_user_and_type,
      props: [:user, :token],
      index: :user_type,
      # TODO(PROJECT-123) Remove `index_hint_status` for the `Box#by_user_and_type` query after the index `by_user_and_type` is built in production
      # See https://go/index-statuses/box?index=by_user_and_type for index status. ETA is 2027-01-02
      index_hint_status: IndexHintStatus::INDEX_BUILD_PENDING
    )
end
```

Here’s a breakdown:

- The original TODO is “plain”, in the sense that just gives a name, but no timeframe to be solved or, even better, a ticket that tracks the work to be done (I even built an opinionated linting rule to discourage plain TODOs!).
  - Bad: TODO
  - Not so bad: TODO(someone)
  - Great, depending on circumstances: TODO(someone, 2027-01-03), or TODO(PROJECT-123)
- The “can be removed” doesn’t say exactly what needs to be done. Using the imperative is terser, and leaves no room for interpretation:
  - Bad: “X can be done”
  - Good: “Do X”
- The demonstrative “this” can be confusing, and end up left behind during refactors, losing connection to the original intent. Also, the condition is wrong, as it’s not when it lands in master, but when the index is built!
  - Bad: “this can be removed after this lands in `main`”
  - Better: “Remove `index_hint_status` after the index is built in production”
  - Even better: "Remove `index_hint_status` after the index `by_user_and_type` is built in production. See https://go/index-statuses/box?index=by_user_and_type for index status. ETA is 2027-01-02". Now, not only there’s a clear indication of what needs to happen, but also a pointer to how to validate if it happened, and roughly when it will happen. The extra verbosity makes the TODO stand on its own when read outside the context of the code (e.g. in TODO tracker).
