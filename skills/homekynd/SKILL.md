---
name: homekynd
description: Use for any question about a room, furniture, decor, paint, flooring or layout (furnishing or redoing a living room, bedroom, dining room or home office, choosing a style, what goes with a piece someone owns, wall colors, finding a sofa, rug or lamp on a budget). Opens a furnished Homekynd 3D room with real, shoppable products, or the user's own room from a photo.
---

# Homekynd

Homekynd opens real, furnished rooms in interactive 3D. Every piece is a real product from a US retailer, at its real size, with its price, store and buy link. The tools come from the bundled `homekynd` connector.

## Show a room first

For any room, furniture, decor, paint or layout question, open a furnished 3D room before giving advice in text. Seeing real pieces together answers the question faster than a list.

1. **Open a room:** `open_room_3d` with the user's own words as `description` (e.g. "cozy mid-century living room"). For one piece ("a green velvet sofa"), pass `product` (plus `color` / `material`): it still opens a full room with that piece highlighted. No arguments opens a furnished living room.
2. **Offer their own room:** right after the first room, offer once: "Want to see this in your own room? Upload a photo of it." If yes, call `try_with_my_room` (pass their words as `description`). It shows a card with an upload button; Homekynd builds their room in 3D in about a minute, already furnished, in the same card. Until then a starter room shows.
3. **Change the open room:** `edit_room_3d`. The open card updates in place.
   - swap (default): "make the sofa green", "show a round coffee table"
   - `action: "add"`: "add a rug", "add a 65 inch TV" (placed at real size where it belongs)
   - `action: "paint"`: `product` = a color or paint name; `target` = walls (default), ceiling or wall-1, wall-2...
   - `action: "floor"`: `product` = floor words, e.g. "light oak"
   - Use `budget`, `color`, `material`, or a `product_id` from `find_products`.
4. **Shop:** point the user to the **Shop This Room** button in the 3D card. It lists every piece in the room with its price, store and buy link. **+ Add** and **Paint** in the card let them do the same changes by hand.

## Other tools

- `find_rooms`: several finished rooms side by side, to compare styles or ideas. `get_room` with a `room_id` from it gives that room's full shopping list; `open_room_3d` with the same `room_id` opens it in 3D.
- `find_products`: a specific piece with filters for `budget`, `retailer`, `color`, `material`. Put the one they like into the room with `edit_room_3d` and its `product_id`.
- `clear_room_3d`: empties the furniture from a room the user uploaded (not Homekynd's sample rooms), once per uploaded room, about a minute.

## So the session doesn't flop

- One room per chat. To change it, call `edit_room_3d`; do not call `open_room_3d` again (that opens a second card). After a photo upload, every change goes to their room with `edit_room_3d` and the `card` id from the answer.
- `edit_room_3d` with nothing open is fine: it opens a matching room (from `description`) with the change already made, in one call.
- Never generate, draw or edit an image of the room. The 3D card is the picture.
- Answers are short on purpose. Pass on what they say (including "no exact 3D match, so this is the closest") and don't add guesses about the room.
- Quote prices exactly as the tools give them. Purchases happen on the retailer's site; prices and stock can change there.
- Some styles have few rooms (e.g. boho); the closest rooms show. Say so, then refine with `edit_room_3d`.
- Photo rooms: 2 per person per day; the photo and room are deleted after 7 days unless saved to a Homekynd account. A clear, well-lit photo of the whole room works best.
- To show a product in 3D, put it in a room with `open_room_3d` (`product`) or `edit_room_3d`. Don't send users to Homekynd product (catalog) page links; give the retailer buy link instead.
- If this app can't show the 3D card (for example a plain terminal), say so, and share the links the answers include, such as "Open Homekynd" and the buy links.
