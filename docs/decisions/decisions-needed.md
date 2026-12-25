# Decisions Needed

## Is Dialogue Tree a finished demo, or a tool you want to write real stories with?

You last worked on it on 2026-10-24, when you asked for a cleanup and for AI-written stories to be easier
to create and view. That was built and is live, and your website links to it. Nothing has changed
since, and no other project uses it or its story format. As a demo it needs almost nothing more. As a
writing tool for another project it would need a way to send stories there, which is a much larger job.

**Recommendation:** Treat it as a finished public demo. Keep it online, make only small improvements,
and do not connect it to your other projects.

## You asked for a setting to enter your own AI key. Should it still be built?

On 2026-10-24 you asked for a setting where the user enters their AI key, so the page can write
stories itself, and noted that the prompts would need testing. It is not in the app. The copy and paste
route was built, and no record says why the key setting was left out. Building it means the
page would store a visitor's key in their browser and depend on one AI company's service, which needs
upkeep.

**Recommendation:** Leave it out while this is a demo. Copy and paste already works with any AI, free.

## Should a reader's choices be able to change what happens later?

The editor has variables, such as Money, and "If" steps that check them, but nothing in a story can
change a variable. Every "If" step therefore goes the same way on every reading, so that part of the
app looks useful and does nothing for the reader.

**Recommendation:** Yes, as the one feature worth adding: let a choice change a variable. It is small
and makes the "If" step work as a visitor would expect.

## Should the page open with a sample story instead of a blank screen?

A new visitor, including one arriving from your website, sees an empty diagram, and Play says "This
scene has nothing to play yet." They have to build or import a story before they can see what the app
does.

**Recommendation:** Yes. Open with one short sample story that uses each kind of step.
