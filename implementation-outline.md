# implementation outline

Part 1 - Frontend Work
- Add a toggle option inside channel settings like “Only admins can send messages”
- When this is enabled, normal users should not be able to type or send messages
- Show a small note in place of input box like “Only admins can send messages in this channel”
- Also add a small indicator on top so users understand that this channel is restricted
- Make sure this works properly on mobile as well



Part 2 - Backend Work
- Add a new field in channel data like admin_only_posting
- Create/update API so admin can turn this ON/OFF
- While sending message, backend should check:
   - if this setting is ON
   - and if user is admin or not
   - If not admin → block the message and return proper error
   - Make sure this does not affect reading messages


Part 3 - Integration work and verifying
- Connect frontend toggle with backend API
- Make sure changes reflect instantly for all users in the channel
- Write test cases:
    - Admin can send messages
    - Non-admin cannot send messages
    - Add unit tests for both frontend and backend
    - Test properly on different devices and roles