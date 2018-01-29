So at least from the Confluent side of things we have a few things we need to manage, which are outlined below. However some flexibility is included to handle a slightly broader set of requirements. The "table" names are just first-pass suggestions.

*Member*
- Membership level (None, Basic, Business Hours, etc.)
- [Membership] start date (member since)
- [Membership] end date
  - If recurring, then null
  - Should be calculated by the app itself when adding a new membership based on either the membership duration or the occurrence of the same date in the next month (defaulting to the day after if it doesn't exist)
- Birthdate
  - Could be used by the system to guard against meatspace mistakes when assigning Certificates for Certifications that require a minimum age

*Membership*
- Level (name and ID of the membership)
- Duration (length of the membership, in days)
  - Nominal; Confluent calculates their memberships by ending it on the same day in the next month (ex: Feb 7th -> March 7th)
    - If FUSE does it the same way, then we can just drop the pretense of needing configuration options for supporting day-fixed durations
- Short description of membership and features
  - Could be displayed on the POS as a reminder? If there's no real use for it, then this could get dropped

*Certificate*
- Member
- Date Created
- Status (Valid, Revoked, Recertification Required)
- Certifier (links to a person in the member table who signed off on this certification)

*Certification*
- Name (ID?)
- Group
- Minimum Age?

Could also be called "Training", but I can imagine a situation where use of something requires talking to a particular person first to get a box checked to allow use of something even though this doesn't constitute (and isn't intended to be) a proper training.

*Certification Group*
- Name (Woodshop, etc.)

This is just because at Confluent the certifying someone for the woodshop is not granular enough. Stew, for safety and peace of mind reasons, would like to be able to certify people for only particular tools that were covered and tested upon. So there might be Certification entries for Drill Press, Table Saw, etc. all with the Certification Group of Woodshop. This also makes it possible to do section headings or tables for certification listing on the POS screen.

*Certifier*
- Member
- Certification
- Verifer?

This would just be a table indicating which members are able to provide certifications. This is so when entering a certification we can filter the list of members to a smaller list. The verifier field isn't really necessary, but can help aid in questions if someone wants to know who vetted a particular certifier.