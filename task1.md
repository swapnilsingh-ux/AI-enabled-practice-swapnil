## 1. Overview

**Product:** <MatterMost>
**Feature Request:** "<It’d be great if we could make a feature in which we will allow only admins of the channels to send messages.>"

**Brief Description:**
Right now if someone creates a channel on the platform, all the members of that respective channel can send messages in the channel...So as far as professional talks are concerned on the platform, that was getting disrupted as we don't have any checked constraints that which concerned entity can send the message and which can not which ultimately leads to the noisy chaos and important messages which were supposed to persist in the channel's chat for very long time will be overshadowed with useless and less important messages.
---

## 2. Problem Statement

Important messages (e.g., announcements, updates, decisions) get buried under casual or irrelevant conversations. This reduces clarity, wastes time, and makes it harder for users to track critical information.

What happens if we don’t solve it?

- Channels continue to become noisy and disorganized
- Important communication loses visibility
- Users may shift to external tools for structured communication
- Reduced effectiveness of the platform for professional use cases

---

## 3. Unknowns / Open Questions

List all the things that are unclear or missing from the request.

* Should this feature be optional per channel or enforced globally?
* Can admins toggle this setting anytime?
* Should members still be allowed to react (emoji reactions)?
* Can members reply in threads or should that also be restricted?

---

## 4. Assumptions

- Assume this feature is configurable at the channel level, not global
- Assume only channel admins can send messages when enabled
- Assume non-admin users can still read messages
- Assume this feature is mainly for announcement-style channels
- Assume toggling this feature does not delete or alter past messages
- Assume admins want a simple ON/OFF control, not complex permission trees
---

## 5. ✅ Acceptance Criteria\

- When enabled, only admins can send messages in the channel
- Non-admin users attempting to send messages should see an appropriate restriction message
- All users should still be able to view messages in the channel


## 6. ⚠️ Risks

1. Users may not understand why they can’t send messages, leading to frustration
2. Teams might misuse the feature and reduce collaboration unintentionally

---

