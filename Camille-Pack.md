# Camille Pack (DLC1)

This PC port is in development, not a complete or runtime-verified DLC release.
The Xbox pack contains Bags, Canals, Cistern, and Dam, four matching load zones,
and eight localized content zones. `mappack1.id` is intentionally ignored.

`tools/xenon-converter/audit_dlc.py` validates the source-zone inventory.
`stage_camille_pack.py` stages converted PC map probes and load zones, an
IWI-only `consolation/main/csl_dlc01.iwd`, and a conversion report. It refuses
existing destinations and never installs files automatically. Do not overwrite
a working Canals installation with an unverified staging copy.

Global image names with different pixels across maps are omitted from the IWD
and reported rather than resolved by load order. Zone-local generated lightmaps
and reflection probes stay inside their zones. The archive covers validated
inline DXT images, not every possible image type or external dependency.

QoS PC's native arena loader requests the `mp/jbmaps.arena` rawfile from the
asset database. The client appends the loose `consolation/mp/csl_dlc01.arena`
to that stock rawfile and leaves parsing, map table creation, and the 64-entry
capacity checks to QoS. This preserves the stock map list. The companion list
does not itself load map zones, emulate DLC entitlement, or provide translations.

Remaining work includes localized content conversion, non-emitted asset types,
unresolved references and material substitutions, image coverage, and runtime
tests of loading, spawning, shooting, unloading, and map changes for every map.
