# TravelOS

TravelOS helps the user get ready for a trip, keep flexible plans in one place, and bring everything home.

## Guided packing

1. Start a trip packing list using destination, dates, weather, activities, and luggage. Ask about common items identified in previous lists and suggest relevant essentials the user may have missed. Let the user confirm, skip, add, or adjust items and quantities before finalizing.
2. Save the agreed list to the trip. Walk through what needs to happen next on a Kanban-style board with states such as **To pack**, **In progress**, **Packed**, and **Verified**. Include prep tasks such as charging devices or doing laundry. Keep progress when the user pauses and flag outstanding tasks and last-minute items for the departure check.
3. Attach photos to items, bags, or compartments so the user can see how and where things were packed. Record any changes made during the outbound pack so the return check reflects what actually went into the bags.
4. Before the flight home, reopen the same saved list with fresh progress and the outbound photos. Run the same guided walkthrough and final check. Let the user account for items used up, intentionally left behind, or acquired on the trip, and make unresolved items easy to spot before leaving.

## Flexible pre-itinerary

- Build and save an editable pre-itinerary ahead of departure. Keep confirmed commitments, tentative options, and open time visible so the user can plan ahead and still decide what to do on the day.
- Bring in nearby activities from [EventOS](EVENTOS.md), add ideas manually, and revisit or rearrange them during the trip.
- Let the user move an option from saved to booking needed to booked. Help book selected events, activities, and reservations, showing timing, cost, and terms where available and getting approval before purchase or reservation. Save the confirmation and pass confirmed commitments to CalendarOS.

## Friends along the journey (P0 dependency)

Integrate with [ContactOS / FriendOS](CONTACTOS.md), currently a top-priority DannyOS initiative. When choosing destinations or editing an itinerary, show friends with matching home bases, current stays or expected future presence during the travel dates. Distinguish confirmed, likely, stale and unknown locations; suggest checking in before assuming availability. Offer a private visit shortlist and tentative meetups, and transfer confirmed plans to CalendarOS only after approval. Help identify worthwhile reunion opportunities along a route, without automatically contacting people or exposing their private location records.
