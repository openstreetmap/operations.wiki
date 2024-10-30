* Post a retirement message to list [Example](https://lists.openstreetmap.org/pipermail/talk-za/2024-October/001326.html)
* List Admin Set list `info` to something like:
```
<div style="background-color: #ffe6e6; border: 1px solid #ff4d4d; padding: 10px; border-radius: 5px; text-align: center; font-weight: bold;">
This mailing list is now retired. Please join the discussion on the 
<a href="https://community.openstreetmap.org/c/communities/za/57" style="color: #d00000; text-decoration: underline;">South African Community Forum</a>.
</div>
```
* List Admin Set list Privacy `advertised` to No.
* List Admin Set list Privacy `subscribe_policy` to Confirm and approve
* List Admin Set list General `emergency` to Yes.
* List Admin Set list Privacy / Sender Filter `generic_nonmember_action` to discard.
* List Admin Set list Privacy / Sender Filter `member_moderation_action` to reject
* Later: Final step is `rmlist` cli to deleted list, archive kept by default.