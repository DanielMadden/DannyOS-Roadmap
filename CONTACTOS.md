# ContactOS

ContactOS is the people layer of DannyOS. FriendOS lives inside it.

**Priority: P0 — top-priority DannyOS initiative (2026-12-24).** Prioritize the travel-aware friendship directory and rapid contact capture as the first delivery slice. Travel is now a major part of life, and the system must help preserve friendships formed around the world and intentionally reconnect in person.

## Intent

I am not naturally good at maintaining friendships. I forget to reach out, and I sometimes forget how much I enjoy spending time with someone. I can also keep spending time with people I do not enjoy simply because the pattern already exists.

ContactOS should give me better memory and better signals. It should help me decide where to invest my time without pretending that a score can define a human being or make the decision for me.

## People in scope

- Friends
- Family
- Acquaintances
- Work relationships
- Formerly close relationships
- Anyone else I have meaningfully interacted with and may want to remember

Each person can have a relationship type, closeness level, local/remote status, city or general area, contact information, birthday, important context, and interaction history.

## Global friendship and travel network (P0)

- Capture a new friend in seconds on mobile, ideally through Android-first quick entry, contact sharing, or VoiceOS. A name or social handle is enough to start; enrich later.
- Distinguish where someone is **from** (city/country), where we **met** (city/country, date, optional trip/event and context), where they **currently live or are staying**, and where they **expect to be in the future**.
- Support multiple home bases and time-bound future travel or relocation plans rather than a single permanent location.
- Record date ranges, last-confirmed date, source (self-reported or manually recorded), and uncertainty. Clearly distinguish confirmed location, likely future location, and unknown or stale information.
- Provide a private map and searchable list of friends by country, city, meeting location, home base, or expected presence during a chosen date range.
- Integrate with [TravelOS](TRAVELOS.md): when a destination or itinerary is considered, surface friends who live there, expect to be nearby, or could reasonably be visited along the route.
- Support a visit/reconnect shortlist, suggested check-ins and visit plans, and calendar coordination via CalendarOS. Ask before contacting anyone or making commitments.
- Make it easy to remember the context of how we met, shared memories and interests, and preferred ways to contact each other through ContactOS, SocialOS and MessageOS.
- Keep locations city/region-level by default, based on voluntarily shared or manually entered information; no covert tracking or scraping. Keep all actual records in private storage, not this public repository.

### P0 delivery sequence

1. Mobile-first contact capture and deduplication (social handle optional).
2. Structured origin, meeting and location history, including future plans and confirmation status.
3. Private map and location/date search.
4. TravelOS destination and itinerary matching, with a reconnect shortlist and reminders.
5. Optional consent-aware updates and approved outreach assistance.

## Proposed scoring model

The model should keep its components separate. A single total can be useful for sorting, but I should always be able to see *why* someone received that result.

### 1. Interaction score

Any meaningful interaction can receive a score from 1–10 with an optional explanation. Supported interaction types should include:

- Text conversation
- Date
- Hangout
- Phone call
- Video call or FaceTime
- Group activity
- Other significant contact

Each interaction should record its type, date, participants, duration when useful, relevant activity or context, score, and optional notes.

The system calculates:

- All-time average
- Rolling 30-day average
- Rolling 90-day average
- Rolling 180-day average
- Recent trend
- Number of scored interactions in each window
- Average and trend by interaction type

The number and type of interactions matter. A 10 based on one text exchange should not appear as certain or comprehensive as a 9 based on twenty interactions across multiple settings.

### 2. Commonality score

I maintain a tag library. Each tag has:

- A name
- A positive or negative direction
- A weight showing how much it matters to me
- An optional category, such as interests, values, lifestyle, personality, or relationship dynamics
- An optional note explaining what the tag means to me

A person’s commonality score is the sum of their weighted tags. Positive shared interests and valued qualities add points. Negative compatibility factors subtract points.

Example positive tags might include metal, EDM, gaming, travel, deep conversations, creativity, ambition, or local adventures. Example negative tags might include shallow interactions, behavior I find annoying, heavy drinking, smoking, vaping, or a relationship dynamic that creates too much pressure.

Tags are private personal observations. They are not diagnoses, objective measures of intelligence or worth, or information to share with the person being scored.

### 3. Personal score

I can give each person a direct 1–10 personal score and explain the reason. This captures my own judgment when the calculated signals do not tell the whole story.

The system keeps the current score and a private history of previous scores, reasons, and dates.

### 4. Pressure and boundary signals

Some relationships create more responsibility than I want. For example, feeling like I am someone’s only friend or entire support system creates pressure and may mean I should keep more distance.

These should be explicit private signals, not hidden assumptions. They can reduce recommended contact frequency or trigger a suggestion to reassess boundaries.

### 5. Contact recommendation

A future recommendation model may consider:

- Time since last meaningful contact
- Desired contact frequency
- Relationship type
- Whether the person is local
- Interaction score and trend
- Commonality score
- Personal score
- Pressure or boundary signals
- Upcoming birthday or important event
- Existing plans already on the calendar
- Differences between text, call, date, and in-person interaction scores

The output should be an explainable suggestion such as:

- Reach out soon
- Plan something
- Maintain the current rhythm
- Give this relationship more space
- Reassess the relationship
- Consider intentionally ending contact

No single low score should automatically produce a major recommendation. Recent scores should be shown with context, and the final choice always stays with me.

## Birthday and reminder system

- Store birthdays and the person’s preferred contact method.
- Remind me in advance when a gift, card, or plan may be appropriate.
- Remind me again on the birthday.
- Let me mark the acknowledgment complete.
- Avoid repeatedly nagging me once I have acted.

## Unified contacts

ContactOS should support social-only contacts, with no phone number or email required. A contact can have multiple accounts on the same or different platforms, such as Instagram and Facebook. Each account can record its platform, handle, profile link, and optional display name. Account links should be confirmed before merging identity records, and handle changes should be correctable.

ContactOS should let the user select which people and accounts to follow in [SocialOS](SOCIALOS.md). Relationship tags and priorities can suggest people for review. The watchlist and linked identities should remain private.

ContactOS should eventually become the private source of truth across iOS, Android, and Windows while syncing safely with the platforms I use.

The first version should focus on importing, matching, and deduplicating contacts rather than immediately replacing native contact systems. It should preserve source identifiers so sync can be reversible and auditable.

## Privacy and safety boundary

ContactOS contains sensitive information about real people. The application data must be private even if this roadmap is public.

The public repository must never contain:

- Contact details
- Birth dates tied to identifiable people
- Private notes or interaction histories
- Personal scores or tags
- Email or message content
- Precise locations
- Inferences presented as facts about another person
- Authentication credentials or provider tokens

Access should be encrypted, permissioned, exportable, and deletable. Integrations should use the minimum data necessary, and any automated message or consequential action should require user approval.

## Definition-readiness checklist

- [ ] Define the P0 travel-aware contact/location model, mobile capture flow, map and TravelOS matching rules.
- [ ] Define freshness and confidence rules for current and future location records.
- [ ] Confirm whether ContactOS remains the umbrella with FriendOS inside it.
- [ ] Define relationship types and whether one person can have more than one.
- [ ] Define the interaction types that can receive scores.
- [ ] Define which interaction fields are required for each type.
- [ ] Decide whether different interaction types receive different weights.
- [ ] Decide how the overall score is calculated—or whether sorting by separate scores is better.
- [ ] Define how much recent interactions outweigh older ones.
- [ ] Define confidence rules for people with very few scored interactions.
- [ ] Build the initial positive and negative tag library and weights.
- [ ] Define contact-frequency options and reminder behavior.
- [ ] Define birthday reminder timing.
- [ ] Choose the first contact sources to import.
- [ ] Define duplicate-matching and conflict-resolution rules.
- [ ] Define what information belongs in Notion versus a more private encrypted data store.
- [ ] Define consent, retention, export, deletion, and account-recovery rules.
