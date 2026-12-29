# Technical status, history and roadmap

- **Navigation research:** prior host tests exercised simulated route events. Physical analog display of CarPlay guidance is not established.
- **V7C music research:** a controlled experiment compared media output with native USB for matching track metadata. This supports the proposed media path at the serialization layer; it does not establish that the physical cluster accepts the new metadata or follows track changes.
- **Initial documentation snapshot:** no firmware or executable assets, no installer, no vehicle write. Original audit materials remain separate and private.

Next: keep recordings and vehicle observations distinct; establish a supported integration and recovery route independently before calling the work deployable. Any future code publication must be preceded by a review of the exact files and their redistribution rights.

## RC4 v11 — laboratory milestone (2026-12-29)

The navigation research candidate is frozen at v11. An isolated laboratory application-level test reports 154 observations across two runtime modes and 28 intentionally invalid evidence-record checks; the reported observations and controls are counted separately. The tests covered simulated route progress, end-of-route clearing, disconnect/reconnect and delayed service availability. An archive integrity review confirmed that the final evidence package identifies the unchanged candidate and that its manifest matches.

**Offline research: GO. Physical installation: NO-GO.** The actual phone data path, real instrument-cluster display, complete device startup and safe recovery have not been demonstrated. An authorized, independent hardware acceptance environment is the next milestone. No executable, firmware change, installation procedure or private archive is published here.
