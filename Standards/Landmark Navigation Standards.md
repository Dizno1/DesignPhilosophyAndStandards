# Landmark Navigation Standards

## Purpose

Landmarks provide fast structural navigation for screen reader users. They must remain sparse, predictable, and useful.

A landmark is not decoration and it is not a substitute for heading structure. Every additional landmark becomes another stop for users navigating by region, so a landmark must earn its place by making an important destination easier to reach.

## Default page landmark model

A standard Open Door Design page should normally expose only these primary landmarks:

- Banner.
- Primary navigation.
- Main.
- Footer or content information.

Headings organize ordinary content inside Main. Ordinary sections do not become named regions merely because they have headings.

## Additional landmarks

Add another landmark only when a distinct interactive or functional object is important enough that a screen reader user would reasonably want to jump directly to it using region navigation.

Appropriate examples include:

- Carousels.
- Video players.
- Audio or other media players.
- Complex interactive tools or application workspaces.
- Search areas or other substantial functional components when direct landmark navigation materially improves the workflow.

The test is practical: would a user reasonably navigate by region specifically to reach this object? If not, it probably should not be a landmark.

## Avoid landmark noise

Do not create named regions for ordinary content sections such as Recent Milestones, Currently Building, Available During Development, introductory copy, or similar heading-based content.

Avoid patterns that unintentionally turn every content section into a landmark, including unnecessary `role="region"`, `aria-label`, or `aria-labelledby` on ordinary sections.

Do not wrap Main content in a redundant named article or region when Main already provides the useful structural destination.

A long page may contain many headings while still using only the four default landmarks. Screen reader users can use heading navigation for content sections and region navigation for major structural or functional destinations.

## Special components

Carousels and media players should retain purposeful named landmarks because direct access to those interactive components is useful.

The accessible name should identify the component clearly without repeating surrounding text unnecessarily.

## Multiple navigation areas

When more than one navigation landmark exists, give each navigation area a concise, useful accessible name such as Primary navigation, Lesson navigation, or Community navigation.

Do not add secondary navigation landmarks unless they represent a real navigation system rather than a collection of ordinary links.

## Screen reader efficiency

Open Door Design treats efficient nonvisual navigation as a design requirement. A technically valid landmark structure can still be a poor design if it makes region navigation noisy or duplicates heading navigation.

The intended separation is:

- Heading navigation moves through content structure.
- Region navigation moves through major page structure and important interactive objects.

These navigation systems should complement each other rather than duplicate each other.

## Release testing

Before release, test the landmark model with a real screen reader.

Verify that:

- The normal page skeleton is Banner, Primary navigation, Main, and Footer unless a justified exception exists.
- Every additional landmark has a specific navigation purpose.
- Carousels, video players, audio players, and comparable special objects remain directly reachable when appropriate.
- Ordinary H2 and H3 sections do not appear as unnecessary region-navigation stops.
- Main is not redundantly duplicated by an enclosing named article or region.
- Region navigation remains short, predictable, and useful.
- JAWS region navigation and the landmarks list reflect the intended architecture.
- NVDA is also tested when practical to distinguish application behavior from screen-reader-specific verbosity.

Landmark counts are not a conformance target by themselves. The goal is the minimum number of landmarks needed for efficient navigation.
