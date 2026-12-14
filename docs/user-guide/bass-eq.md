# Bass EQ

Many enthusiasts believe some movie soundtracks are high-pass filtered during mastering, reducing low-frequency content that was originally present in the mix. Bass EQ (BEQ) attempts to restore that bass using pre-made filters from the community-maintained [BEQ Catalogue](https://beqcatalogue.readthedocs.io), which contains filters for many film and TV titles. Background on the technique is available in the AVS Forum thread [Bass EQ for Filtered Movies](https://www.avsforum.com/threads/bass-eq-for-filtered-movies.2995212/).

!!! note
    Bass EQ is available with **Pre** placement. With **Post** placement, PEQ editing must be
    unlocked. A BC or ART filter stored in any speaker layout locks **Post** editing.
    See [PEQ Placement](peq.md#peq-placement).

## Downloading the Catalogue

On first use, click **Download BEQ catalogue**. You can leave the page while the download
continues or click **Cancel** during the transfer.

The HTP-1 saves the catalogue so you can browse and apply filters offline. Downloading or
updating the catalogue and viewing response charts require an internet connection.

When you open Bass EQ, the HTP-1 checks for updates, normally at most once a day.
You can keep using the saved catalogue during an update, even if it fails.
After a failed update, click **Retry** to check again.

## Finding a Filter

Search the catalogue using the fields at the top of the page:

- **Title** — free-text search.
- **Type** — Movies or TV Shows.
- **Year**
- **Source** — the streaming service, disc, or other release the filter was measured from.
- **Language**
- **Author** — the contributor who supplied the filter.

Results appear in a paged list. Click **Page … of …** to jump to a page. Select an entry to view
its details beside the list or in a dialog on narrow screens. Click a chart to enlarge it.
Browsing does not apply the filter. The currently applied entry has an **Applied** badge.

![Bass EQ page filtered by Author, with a selected title's detail panel](images/ui-bass-eq-author.jpg)

## Applying a Filter

Choose the entry matching your soundtrack's source, edition, and audio format, then click **Apply**
in the title details. This replaces the previous BEQ filter, applies the new one to every active
subwoofer and switches PEQ on without changing its placement.

Bass EQ can reuse bands marked **BEQ** and zero-gain PEQ or shelving bands. It skips bypassed
bands. If any active subwoofer has too few free bands, the existing filters stay in place.

The **Active BEQ Filter** panel identifies the applied catalogue entry. Click the linked title
to return to its details. This clears only the search fields that hide the entry.

![Bass EQ with Blade Runner 2049 applied while Blade Runner is selected for browsing](images/ui-bass-eq-applied-browsed.jpg)

## Clearing a Filter

Click **Clear** to reset the bands marked **BEQ**. Their previous settings are not restored.
Other PEQ bands are left unchanged.

Clearing BEQ switches PEQ off only if all remaining bands on all channels are neutral.
PEQ stays on if any band has nonzero gain or uses an all-pass, low-pass or high-pass filter.
This includes settings saved in bypassed bands.

BEQ is also cleared automatically when changing inputs, powering off, waking from standby,
or starting the unit. Automatic clearing works with the web interface closed.

With **Post** placement, clear BEQ before switching to **Pre**. If you transfer a BC or ART
filter to any speaker layout while **Post** is selected, the HTP-1 automatically clears BEQ
when the transfer finishes. PEQ stays at **Post**.
