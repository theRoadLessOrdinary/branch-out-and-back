
## Notes copied from Claude memory (2026-12-06)

## project_inkscape_branch_out_and_back

Built 2026-10-08. Location: `~/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/branch-out-and-back/` (`branch_out_and_back.py` + `.inx`, menu Extensions > Path Tools, id `maps_edge.branch_out_and_back`, no dialog).

Purpose (embroidery): one continuous stitch line that goes up the trunk to the junction, out the branch to its tip, back along the exact same line, then on along the trunk. The two passes lie exactly on top of each other.

Rules the user set:
- Input is exactly two selected nodes: the branch's end node and the trunk node where it attaches.
- Nodes are joined directly, no connecting segment. If they are not in exactly the same place, both move to the average of the two positions.
- When the user draws the two passes apart in a screenshot, that is only to show path direction, not a wanted gap.

My own additions: the branch is whichever selected node is an end node of an open path; stops with a message if both or neither are end nodes, if a path has a path effect, or if an arc segment sits at or before a selected node that is not node 0 (same arc node-numbering limit as [[reference-svg-three-node-circular-arc]]). Result keeps the trunk's object/id/style; the branch object is removed. Junction (both visits) and tip are set to corner nodes.

Status: tested from the command line only (9 cases, measured + rendered). Not yet run from inside Inkscape.
