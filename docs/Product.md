# What we are building

A person points an iPhone at a room, object or exterior and leaves with a useful 3D model. The app identifies the smallest extra movement that could materially improve the chosen result. A room should take a short walkthrough. A detailed export may finish later.

## First useful outcome

Finish a modest room on a standard iPhone with no paid inference. Walk a little, confirm the floor outline, see estimates, correct a corner, save, reopen and inspect the 3D shell. A flat plan is useful when height is unknown. Do not quietly assume a ceiling height. A confirmed height enables the 3D room milestone.

## Hardware and output

| Goal | Basic | Auto on supported LiDAR phones | Evidence of completion |
|---|---|---|---|
| Room | ARKit camera and motion, floor mapping, guided corners and optional known length | RoomPlan proposes structure. Depth quality helps when available | Editable boundaries, openings and heights, 2D plan, 3D room where supported by evidence |
| Object | Guided multi-view photos, poses and a real reconstruction path under test | Compatible native Object Capture or photogrammetry plus scale checks | A textured surface that can be viewed, saved and exported, with missing regions labelled |
| Exterior | Overlapping lateral and angled passes anchored by local measurements | Use depth nearby and photos at distance | Observed façade or terrain with scale status, partial boundaries and a reusable export |

Apple’s iOS photogrammetry runs on selected supported LiDAR devices. Basic needs a separate path. Establish known-camera multi-view feasibility before promising dense results. A capture archive is a legitimate fallback and must be labelled as one. It does not satisfy the ordinary-phone 3D model milestone.

## Decisions to keep explicit

- Object, Room and Exterior are the capture goals. Auto chooses hardware. A switch allows Basic on a Pro. Range, quality and surface visibility inform the prompt for each region. Never force the person to classify the distance.
- Close views favour focus, overlap and texture. Room views favour boundaries and scale. Far views favour lateral separation and reference lengths. These can coexist in one image. Treat roughly 1 m and 5 m as prototype bands only. Physical focus and reliable depth vary.
- Quick aims for structure. Standard adds openings and priority detail. Detailed offers voluntary coverage passes. Start with Standard and a single Finish action. Keep quality selection out of the way until it changes results.
- A regular iPhone needs a camera-only path. Explicit user corner placement and scale confirmation are valid fallbacks. The design can use native Vision assistance. Heavy learned depth is a separate evaluation. No paid inference or external service is required by the design.
- Work locally and save the useful result first. Test heavier processing on the phone and offer a user-initiated Mac bundle if necessary. Measure costs separately. No cloud upload in the initial product. Avoid claiming every detailed model is feasible offline until measured.
- Proposed outputs are a 2D PDF and versioned JSON for rooms, a packaged textured mesh with units or a compatible USDZ for objects, and a measured visible surface for exteriors. Prioritise editable geometry over optional display-only effects.

## Data contract

Each project contains a version, explicit coordinate system, metric scale status, reference lengths, independent check lengths, capture goal, active capture path and revision history. Observations carry pose, calibration, time, supported surfaces and quality. A correction keeps its original source. A subscan has its own transform and scale. Pair it with the parent only after checking alignment. An app can improve appearance without changing measured dimensions.

## Scope boundaries

This is a consumer planning aid. No surveying, safety-critical clearance or fabrication claims. Missing views stay missing. No offline radio-imaging promise. No requirement for a cloud backend, external hardware, subscription, companion Mac app, public release or photorealistic walkthrough in the first milestone.
