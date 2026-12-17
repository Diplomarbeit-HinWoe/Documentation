# Diploma Thesis Outline

## Title

ArtAdmin – Provenance Management, Image-Based Object Identification and Depth-Camera-Assisted Measurement for Historical Objects

## Preliminary pages

- Title page
- Declaration of Academic Honesty
- Abstract
- Zusammenfassung / German version of Abstract
- Table of Contents
- List of Figures
- List of Tables
- List of Abbreviations
- List of Terms, optional

---

## 1. Introduction

Expected length: 5–7 pages

### 1.1 Project context and motivation [W,H]

- Introduction to the cooperation with St. Florian Monastery.
- Relevance of historical objects and collection documentation.
- Role of ArtAdmin as a diploma-thesis project.
- Joint project scope and division of responsibilities.

### 1.2 Initial situation and problem statement [W,H]

- Existing use of spreadsheets, analogue documents and heterogeneous records.
- Fragmented information about objects, provenance, sources, images and measurements.
- Practical difficulties when searching for objects or comparing records.
- Need for a central, structured and maintainable information system.
- Research and engineering questions:
  - Which information must be recorded for historical objects and their provenance?
  - Which data standards are suitable for structured and interoperable provenance documentation?
  - To what extent can a depth camera support non-contact measurement of historical objects?
  - How can image similarity search assist object identification and duplicate detection?
  - How can these functions be integrated into a usable and traceable web application?

### 1.3 Objectives and scope [W,H]

- Develop a web application for structured object and provenance management.
- Design a data model informed by established cultural-heritage and provenance standards.
- Integrate image-based similarity search and duplicate detection.
- Investigate the suitability of a depth camera for object measurement.
- Evaluate accuracy, data quality, usability and practical limitations.
- Scope limitations:
  - ArtAdmin is not intended to replace a complete museum collection-management system.
  - The system does not provide legally binding provenance verification or ownership assessment.
  - The depth-camera component focuses on measurement and selected 3D data processing, not on professional digitization of every object.
  - Full mesh reconstruction is not the primary objective.
  - Camera expenditure is limited to approximately 500€.
  - Results depend on the available test objects, reference measurements, lighting conditions and project time.

---

## 2. Current Situation and Related Work

Expected length: 12–18 pages

### 2.1 Institutional and practical context [W]

- Characteristics of the collection and historical objects relevant to the project.
- Typical work performed by custodians, restorers, archive staff and administrators.
- Existing documents, spreadsheets, photographs and measurement records.
- Practical constraints when handling sensitive or valuable objects.

### 2.2 Current problems and requirements derived from practice [W]

- Unstructured or inconsistent terminology.
- Missing or uncertain values.
- Difficulties in finding related records.
- Lack of explicit source and time relationships.
- Limited change traceability.
- Risk of duplicate records.
- Manual effort required for measurements and comparisons.

### 2.3 Provenance and collection-data standards [H]

#### 2.3.1 W3C PROV and general metadata models

- Provenance concepts such as entities, activities and agents.
- Relevance to change history and traceability.
- Distinction between a general provenance model and a museum-specific object-data model.
- Dublin Core and related metadata models:
  - General metadata concepts.
  - Advantages for simple interoperability.
  - Limitations for detailed provenance chains.

#### 2.3.2 CIDOC CRM and museum-specific standards

- Event-oriented modelling of cultural-heritage information.
- Strengths for historical context, actors, places and events.
- Complexity and implementation implications.
- LIDO:
  - Role as an exchange format for museum and cultural-heritage object information.
  - Relevance to object records and interoperability.

#### 2.3.3 Operational and linked-data standards

- SPECTRUM and Europeana Data Model:
  - Relevance to collection procedures and linked cultural-heritage data.
  - Distinction between operational documentation, exchange formats and semantic models.

### 2.4 Collection management systems and object identification [W]

#### 2.4.1 Existing collection-management solutions

- Categories of existing museum and collection-management systems.
- Typical features: object records, media, loans, locations, conservation and search.
- Comparison with ArtAdmin's limited project scope.
- Reasons why an existing system may not fully satisfy the specific requirements of St. Florian Monastery.
- Note: The final text should name only products that have been systematically investigated and should separate vendor documentation from peer-reviewed or official-standard evidence.

#### 2.4.2 Approaches to object identification

- Terminology: *instance re-identification* (finding the same physical object again from a new photo) vs. category recognition vs. duplicate-file detection. ArtAdmin implements re-identification ("photo search"), not an automatic duplicate warning.
- Exact and near-duplicate detection (literature context only, not evaluated in the project):
  - File hashes for byte-identical files; perceptual hashes for resized/recompressed copies.
  - Why both fail for a new photo of the same object (other viewpoint, lighting, background).
- Global hand-crafted descriptors:
  - Colour and texture histograms (HSV histogram, LBP).
  - Evaluated as baseline `histogram` in the project.
- Local image features:
  - Keypoints and descriptors (ORB, SIFT/RootSIFT), ratio test, RANSAC spatial verification.
  - Suitability for planar/rigid scenes vs. 3D objects under large viewpoint changes.
  - Evaluated as baselines `orb` and `rootsift`.
- Deep image embeddings:
  - Self-supervised Vision Transformers (DINOv2) as general-purpose instance-retrieval features.
  - Cosine similarity on L2-normalised embeddings; vector search (exact KNN vs. approximate indexes such as HNSW).
  - Fine-tuning vs. a lightweight learned projection head on frozen features (supervised contrastive loss).
  - Patch-level (local) features of ViTs for fine-grained discrimination of near-identical objects.
- Re-identification evaluation practice:
  - Gallery/query protocol, rank-k/CMC, mAP, mINP, development/test split.
- Need for score calibration and human verification: a similarity score is not proof of identity.
- Sources: start from the papers named in the "Related work in brief" sections of `docs/reid-evaluation/improvement-study/README.md` (§10) and `twin-study/README.md` (§13) in the ArtAdmin repo, then find and cite the primary publications (DINOv2, RootSIFT, spatial verification, query expansion, mINP, supervised contrastive learning, Platt scaling).

### 2.5 Approaches to 3D measurement [H]

#### 2.5.1 Traditional and image-based methods

- Manual measurement:
  - Reference measuring tools and their practical advantages.
  - Contact-related risks and operator dependency.
- Photogrammetry:
  - Image-based reconstruction and dependencies on texture, overlap, lighting and camera calibration.

#### 2.5.2 Depth-camera technologies and project hardware

- Depth camera principles:
  - Stereo triangulation.
  - Structured light.
  - Time-of-flight measurement.
  - Typical error sources for reflective, transparent, dark or thin structures.
- Existing camera classes and project constraints:
  - Consumer depth cameras.
  - Professional scanners.
  - Budget, SDK, range, portability and integration criteria.
  - The RealSense D456 as the available project hardware.

---

## 3. Proposed Solution

Expected length: 15–22 pages

### 3.1 Solution overview and requirements [H,W]

- Purpose and target users of ArtAdmin.
- Main use cases.
- Scope of the first usable system version.
- Relationship between provenance management, object identification, image search and depth-camera measurement.
- Functional requirements with unique identifiers.
- Quality requirements.
- Prioritization into mandatory, desirable and optional requirements.
- Acceptance criteria.
- Traceability from requirements to implementation and test cases.

### 3.2 User roles and use cases [W]

- Custodian or collection staff.
- Restorer or conservation staff.
- Archive staff.
- Administrator.
- Authentication, authorization and role-specific capabilities.
- Recommended use cases:
  - Create and edit an object record.
  - Record provenance events and sources.
  - Upload and manage images and documents.
  - Perform a measurement with the depth camera.
  - Search using text, metadata and filters.
  - Find an existing object from a photo (photo search / re-identification, upload or phone camera).
  - Inspect the history of changes.
  - Interact with ArtPilot (AI copilot) for natural-language queries and prefilled create/edit forms (AI fill from photo and description).
  - Import existing collection data (spreadsheets, Word documents, ZIP photo archives) with ArtPilot: preview, approve, then review the created AI drafts.
  - Review AI drafts and AI change proposals on the drafts page: accept, edit or discard.
- Role-specific capabilities relevant to these use cases:
  - Photo search requires the `ViewEntities` policy and only returns objects of the active institution.
  - ArtPilot is available only where the institution's AI setting is on (switched by global administrators).
- Form-usability decisions for collection staff (object create form, #914–#934): required fields first, collapsible optional details, sticky form actions, jump to missing field, save-and-create-next, remembered room/source, single tag field, measurement presets.

### 3.3 Decision methodology and data model [H]

- Definition of evaluation criteria.
- Weighting and scoring method.
- Handling of qualitative and quantitative criteria.
- Limitations of decision matrices.
- Separation of evidence-based findings from project-specific preferences.
- Comparison of W3C PROV, CIDOC CRM, LIDO, Dublin Core, SPECTRUM and a project-specific model.
- Selection of complementary rather than mutually exclusive concepts where appropriate.
- Justification of the model used by ArtAdmin.
- Mapping of object records, provenance events, agents, places, sources and media.
- Handling of uncertainty, missing values and conflicting historical evidence.

### 3.4 Technical architecture decisions [H]

#### 3.4.1 Measurement and similarity approaches

- Depth-camera approach:
  - Comparison of manual measurement, photogrammetry, depth-camera measurement and full 3D scanning.
  - Evaluation criteria: cost, contactlessness, expected accuracy, data quality, processing effort, portability and integration.
  - Decision to focus on measurement rather than complete mesh reconstruction, if supported by the performed experiments.
  - Definition of the intended measurement output and its acceptable uncertainty.
- Image similarity and duplicate detection:
  - Comparison of file hashes, perceptual hashes, local features and embeddings.
  - Decision on a staged or combined approach.
  - Definition of similarity categories.
  - Human confirmation as part of the workflow.
  - Risks of false positives and false negatives.

#### 3.4.2 Storage and deployment architecture

- Search and data storage:
  - Relational database for structured data.
  - Search index for full-text and filtered retrieval.
  - Object storage for image and measurement files.
  - Synchronization and consistency considerations.
- Architecture and deployment:
  - Monolith versus service-oriented architecture.
  - Local development, self-hosted deployment or cloud deployment.
  - Docker and orchestration strategy.
  - Authentication provider and authorization model.
  - Backup, monitoring and maintenance considerations.

### 3.5 End-to-end workflows [H]

#### 3.5.1 Object registration workflow

1. User authenticates.
2. User creates an object record.
3. Metadata, provenance information and sources are entered.
4. Images and documents are attached.
5. Optional depth-camera measurement is performed.
6. The record is validated and stored.
7. Search indexes and audit information are updated.

#### 3.5.2 Similarity search workflow

1. User uploads or selects an image.
2. The image is preprocessed.
3. Features or embeddings are generated.
4. Candidate records are retrieved.
5. Similarity scores and relevant metadata are displayed.
6. The user confirms, rejects or postpones the duplicate warning.

### 3.6 Security and integrity concept [H]

- Authentication and authorization.
- Role-based access control.
- Audit logging and version history.
- Integrity protection and its limitations.
- Precise use of terms such as *traceable*, *tamper-evident* and *tamper-resistant* instead of claiming absolute forgery protection.

- [W] ArtPilot (AI copilot) security concept:
  - Implemented on `main` (see `openspec/specs/artpilot-copilot/spec.md`):
    - The copilot never changes live records directly: it reads/searches and opens forms with prefilled values that the user saves; imports only create quarantined AI drafts or change proposals (see below).
    - It reads with the user's own permissions in the active institution ("sees only what the user sees").
    - AI is enabled per institution; only global administrators switch it; requests are rejected (403) before the provider is contacted.
    - Only configured models are accepted (400 otherwise).
    - Answers load no remote media until the user clicks (data-exfiltration / tracking protection).
  - AI importer (branch `371-ai-importer`, #559, source of truth: `openspec/specs/ai-import/spec.md` and the archived OpenSpec changes on that branch):
    - Import scripts are written by the LLM in Python and run in the browser in the Monty WASM sandbox inside a Web Worker: no file system, no network, only whitelisted host functions.
    - Resource limits: 10 min wall clock, caps on staged records, lookups, table rows/cells, file sizes and photo attachments (`script-limits.ts`).
    - Preview first: every run is a server-side dry run unless explicitly persisted; persisting requires a successful preview of the exact same script and operations (operations hash).
    - Approval only through the "Approve import" button, never through a chat message or a tool call, so the model cannot approve itself.
    - Quarantine: imported records are AI drafts (`Status.Generated`); they and their photos are invisible in search, photo search and live records until accepted. Live records never refer to AI drafts.
    - Changes to existing records only as AI change proposals with a stored diff; applied at most once and refused if the target changed after the proposal (optimistic concurrency).
    - Separate permissions: the `Ai` role creates drafts, the `Draft` role accepts or discards them.
    - Tenant isolation: drafts and their photos belong to the active institution (404 otherwise); chat files kept in the browser are restored only for the same user and institution.
  - Data-protection aspect: which data is sent to the external LLM provider (OpenRouter); ZIP archives stay in the browser, only single photos are uploaded.
- [W] Photo search security: tenant scope and entity-access filtering in SQL before the result limit; unreadable images reported as client errors without internal details.
- Integrity protection and its limitations.
- Precise use of terms such as *traceable*, *tamper-evident* and *tamper-resistant* instead of claiming absolute forgery protection.
---

## 4. Technical Description

Expected length: 35–50 pages

### 4.1 System architecture and frontend [H,W]

#### 4.1.1 Overall architecture

- Overall component architecture.
- Frontend, backend, databases, search engine, object storage, identity provider and camera component.
- Logical and deployment views.
- Main data flows.
- Synchronous and asynchronous communication.
- Error and recovery paths.

#### 4.1.2 Frontend implementation

- Angular application structure.
- Component and service responsibilities.
- Navigation and information architecture.
- Forms, validation and user feedback.
- Object list, filters and detail view.
- Provenance-entry interface.
- Media-management interface.
- Measurement interface.
- Similarity-search interface.
- Responsive design and accessibility measures.
- Design decisions for non-technical users.

### 4.2 Backend and data model [H]

#### 4.2.1 Backend architecture

- ASP.NET Core architecture.
- Layering and separation of concerns.
- REST resources and endpoint groups.
- Request validation and error handling.
- OpenAPI documentation.
- Logging and health checks.
- Media handling.
- Search-index synchronization.
- API protection through authentication and authorization.

#### 4.2.2 Object and provenance data model

- Conceptual model.
- Entity-relationship model.
- Object, provenance event, agent, place, source, media and measurement entities.
- Relationship between object history and W3C PROV concepts.
- Mapping to CIDOC CRM and/or LIDO concepts where applicable.
- Controlled vocabularies and identifiers.
- Mandatory, optional and repeatable properties.
- Representation of uncertainty and unknown information.
- Versioning and audit records.
- Pending-import entities: temporary storage for chatbot-generated changes awaiting approval.

#### 4.2.3 ArtPilot architecture and AI importer [W]

Source of truth for the importer: branch `371-ai-importer` (#559), `openspec/specs/ai-import/spec.md`.

- Copilot architecture:
  - Angular copilot panel with tool calling; LLM requests via the backend `CopilotService` to OpenRouter; allow-listed models; per-institution AI gate.
  - Tools instead of generated SQL: `search_records`, `list_records`, `get_record`, `get_create_schema`, `open_create_form`, `open_edit_form`, `navigate`, `configure_dashboard`, `view_images`, `convert_file_to_markdown` (MarkItDown), `extract_images_from_document`, `run_import_script`, `update_draft`, …
  - Reads with the user's own permissions; direct record changes only through forms the user saves.
  - Vision: up to 8 photos per request; text description fallback for models without image input.
  - Speech-to-text input and AI autocomplete of the object form (AI fill near photo and description).
- Import-script execution:
  - Python executed in the Monty WASM sandbox in a Web Worker; host functions such as `list_files`, `read_table`, document reading, `emit`, `attach_image`, lookups.
  - `ref:<key>` markers link records created in the same run (e.g. new event type plus its events).
  - Limits and abort handling (`script-limits.ts`); progress reporting; photo upload not cut off by the time limit and stoppable.
- Large-file handling in the browser:
  - Own ZIP central-directory reader over `Blob.slice` (ZIP64, CP437/UTF-8 names, deflate via `DecompressionStream`); virtual file ids `<archive>::<path>`; LRU cache of extracted entries.
  - Decision against JSZip / zip.js / fflate (memory, bundle size, licence audit).
  - Chat files persisted in browser storage so an import survives a page reload.
- Preview → approval → persist workflow:
  - Dry run validated on the server; preview overview (records per type, photos, failures) next to the chat input.
  - Approval bound to the exact script and operations; persisting in chunks of 100 via `POST /api/v1/ai-drafts/bulk`.
- AI drafts and change proposals (backend):
  - AI drafts as records with `Status.Generated`; accept cascades children (attributions, materials, measurements, photos, event agents) to Active and indexes them like regular creates; discard removes everything created only for the draft and refuses drafts that are still referenced.
  - `AiChangeProposal` (target, proposed values, diff, `TargetUpdatedAt`, `ProposalStatus` Pending/Accepted/Rejected); concurrency-safe accept.
  - Inventory numbers from the source are kept; duplicates reported in the preview.
  - Endpoints under `/api/v1/ai-drafts` with `Ai` vs. `Draft` policies.
- Request validation and error handling (draft-reference errors, refused unarchive).

### 4.3 Data storage and search [H]

#### 4.3.1 Database and media management

- PostgreSQL schema and constraints.
- Indexes and query strategy.
- Storage of images, documents, depth frames and derived files.
- Metadata and content relationships.
- Backup and restore considerations.
- Data lifecycle and archival considerations.

#### 4.3.2 Full-text search and filtering

- Search-index structure.
- Document mapping and analyzers.
- Full-text queries.
- Filters, facets and sorting.
- Relevance and typo handling, if implemented.
- Indexing workflow and consistency behaviour.
- Search limitations and operational considerations.

### 4.4 Image similarity search (object re-identification) [W]

Primary source: `docs/agent-notes/object-reidentification.md` and the studies in `docs/reid-evaluation/` (ArtAdmin repo). Figure: `diagrams/reid-pipeline.puml`.

#### 4.4.1 Processing pipeline and feature extraction

- Request path: `POST /api/v1/reid/search` (multipart photo, top-k) → `ImageReIdentificationService` (ArtVision) → result entities with score; frontend in global search overlay / image search dialog.
- Model: DINOv2 ViT-S/14 exported to ONNX, 224 px input, run with ONNX Runtime in .NET.
  - Trained re-ID projection head baked into the export: `W · [l2n(CLS), l2n(GeM(patch tokens))]`, 768 → 384 dimensions.
  - Why 224 px instead of 518 px (6.5× faster, not more accurate); why no flip TTA anymore.
- Preprocessing (`ObjectTrimLetterbox`):
  - Crop multi-object catalogue photos to the largest object.
  - Trim uniform background, letterbox instead of centre crop (centre crop cut off wide/tall objects).
  - ImageNet normalisation, L2-normalised embedding.
- Query object isolation (query side only): locate the object from the first pass's patch tokens and embed a crop again for cluttered photos; why it is not applied to gallery images.
- Model compatibility check at startup (stops the API on a wrong embedding size); extractor name as cache/version key.

#### 4.4.2 Gallery storage and retrieval

- `ResourceEmbeddings` table with pgvector `vector(384)`, one row per image and extractor, tenant-scoped.
- Exact cosine KNN in PostgreSQL (`ORDER BY embedding <=> q`), tenant scope, archive and MIME filtering and entity access applied in SQL before the limit.
- Decision: exact scan instead of an ANN index (HNSW) for current gallery sizes; when to switch.
- Asynchronous embedding backfill (hosted service): upload no longer blocks on inference (#738), trigger coalescing, batch size, advisory lock across replicas, failure table with retry backoff and max attempts.
- Rollout of a model/head change: re-embedding, old rows as rollback.

#### 4.4.3 Ranking, twin discrimination and score calibration

- Grouping by entity: best image per object, top-k objects (matches what the user sees).
- Twin stage for identical objects with individual marks (scratch, label, stain):
  - Contrastive patch re-ranking (`TwinDiscriminator`, `TwinReRanker`).
  - Safeguards: twin gate on catalogue-photo cosine (τ 0.91), blending (β 0.2), clean-photo preference.
  - Trade-off between twin accuracy and normal search (aggressive vs. conservative operating point).
- Score calibration: cosine → calibrated percentage for the first card (Platt-scaled knots), remaining cards share the rest, twins share the first card's score; scores never increase down the list.
- UI score bands (≥ 80 Excellent, ≥ 60 Good, ≥ 40 Fair, else Weak) and what "80 %" means.

#### 4.4.4 Robustness and limitations

- Perspective, lighting, background clutter, cropping/zoom, multi-object photos.
- Similar-looking but distinct objects; identical series pieces.
- Objects not in the catalogue (open-set): look-alikes may still be shown with a high score.
- Classical OpenCV pipelines (histogram, ORB, RootSIFT) exist in ArtVision only as evaluation baselines; migration from Emgu.CV (GPL) to OpenCvSharp (Apache-2.0) (#788).
- Note: No claim should be made that image similarity alone proves object identity; the user always confirms.

### 4.5 Depth camera and 3D measurement [H]

#### 4.5.1 Hardware, software and measurement principle

- Hardware and software setup:
  - RealSense D456 hardware.
  - Connection and operating environment.
  - Relevant librealsense functionality.
  - Colour and depth streams.
  - Camera calibration and alignment.
- Measurement principle:
  - Pixel coordinates and depth values.
  - Transformation into camera-space coordinates.
  - Selection of measurement points or regions.
  - Camera tilt from the accelerometer:
    - Forward/backward tilt about the camera X axis and sideways tilt about the camera Y axis.
    - Rotation of camera-space points into a level world frame before distances are calculated.
  - Calculation of length, width and height.

#### 4.5.2 Object segmentation and depth-based edge refinement

- Why raw rembg 2D outlines cause depth errors at object edges.
- The 15-pixel radial depth-drop search algorithm and the choice of its threshold.
- Before/after visual comparison.
- Code listing (15–20 lines).

#### 4.5.3 Data quality and measurement uncertainty

- Preprocessing and data-quality handling:
  - Invalid depth values.
  - Noise reduction.
  - Outlier handling.
  - Spatial filtering.
  - Region selection and segmentation.
  - Preservation of raw data for later verification.
- Measurement uncertainty:
  - For every accuracy result, report:
    - camera model and firmware or SDK version;
    - measurement distance;
    - viewing angle;
    - object dimensions;
    - material and surface properties;
    - ambient and artificial lighting;
    - measurement method;
    - reference instrument and reference uncertainty;
    - number of repetitions;
    - mean error, absolute error and relative error;
    - repeatability and observed outliers.

#### 4.5.4 Measurement versus scanning and limitations

- Difference between measurement and 3D scanning:
  - Measurement aims to determine selected dimensions.
  - A 3D scan aims to capture complete geometry, usually as a point cloud or mesh.
  - Explain why the project focuses on reliable dimensions rather than promising complete geometric reconstruction.
- Limitations for historical objects:
  - Reflective or transparent surfaces.
  - Very dark surfaces.
  - Fine structures and thin edges.
  - Occlusions and inaccessible areas.
  - Small objects and minimum working distance.
  - Object handling and conservation constraints.

### 4.6 Authentication, authorization and auditability [H]

- OAuth 2.0 and OpenID Connect roles in the system.
- Login and token flow.
- Role-based access control.
- Endpoint protection.
- Audit-log structure.
- Version history.
- Integrity mechanisms and threat assumptions.

### 4.7 Deployment and operations [H]

- Container structure.
- Email server.
- Local orchestration and service discovery.
- Kubernetes resources, if used.
- Secrets and configuration.
- Persistent storage.
- CI/CD pipeline.
- Monitoring and logging.
- Backups and restoration.
- Update and rollback strategy.
- Cost and resource considerations.

### 4.8 Testing concept and traceability [W]

- Test levels and their purposes: unit tests (`ArtAdmin.UnitTests`), integration tests with Aspire and a real PostgreSQL/pgvector container (`ArtAdmin.AspireTests`, e.g. `ImageReIdentificationTests`, draft and copilot tenant tests), frontend tests (Angular), end-to-end tests (Playwright, if used).
- Requirement-to-test mapping: OpenSpec requirements and scenarios (`openspec/specs/*`) as testable requirements.
- CI pipeline: what runs on every pull request.
- Re-ID evaluation harness (`ArtAdmin.ReIdEvaluation`) as a separate, local-only tool, deliberately kept out of the solution and CI; it uses the production ArtVision classes.
- AI importer tests: draft workflow and tenant isolation (Aspire), accept/discard cascades, concurrent proposal acceptance, ZIP reader and script-runner unit tests in the frontend.
- Regression tests derived from bugs the evaluator found (Emgu `GetData` copy, matcher index bugs, ORB normalisation, RootSIFT many-to-one matches, non-deterministic SIFT order).
- Test data management: datasets kept out of git and rebuilt by scripts; cited runs committed to `docs/reid-evaluation/`.
- Reproducibility: deterministic runs, recorded git commit, model and settings in every report.
- Separation of development sets from held-out test sets (run once).

---

## 5. Evaluation

Expected length: 20–30 pages

### 5.1 Evaluation methodology and development process [W]

- Hardware and software configuration (re-ID latency measured on a 4-core CPU container; only compare numbers from the same machine).
- Versions of relevant libraries and models (DINOv2 ViT-S/14, re-ID head v1, ONNX Runtime, OpenCvSharp, pgvector).
- Test objects and image dataset (re-ID: public ABO-based benchmarks until a Stift St. Florian dataset exists).
- Evaluation-driven development: development/test split, decisions on the development set only, held-out test set run once, paired significance tests (exact McNemar), confidence intervals.
- Reference measurement equipment.
- Test participants, if usability testing is performed.
- Evaluation period and reproducibility information.
- Threats to validity.
- Project milestones:
  - Initial requirements and planning.
  - Architecture and technology decisions.
  - First functional prototype.
  - Provenance model implementation.
  - Camera integration.
  - Search implementation.
  - Image similarity integration.
  - Testing and refinement.
  - Final deployment and documentation.
- Milestone table structure:

| Milestone | Planned date | Actual date | Result | Deviation and reason |
|---|---:|---:|---|---|
| Requirements completed | To be filled in | To be filled in | To be filled in | To be filled in |
| Architecture selected | To be filled in | To be filled in | To be filled in | To be filled in |
| Core object management implemented | To be filled in | To be filled in | To be filled in | To be filled in |
| Provenance model integrated | To be filled in | To be filled in | To be filled in | To be filled in |
| Depth-camera prototype completed | To be filled in | To be filled in | To be filled in | To be filled in |
| Image similarity prototype completed | To be filled in | To be filled in | To be filled in | To be filled in |
| Evaluation completed | To be filled in | To be filled in | To be filled in | To be filled in |

### 5.2 Provenance data model evaluation [H]

- Coverage of required object and provenance information.
- Ability to represent agents, events, places, sources and media.
- Handling of uncertainty and missing information.
- Consistency and validation results.
- Interoperability considerations.
- Implementation effort and maintainability.
- Remaining gaps compared with the selected standards.

### 5.3 Depth-camera measurement evaluation [H]

#### 5.3.1 Experimental setup and metrics

- Experimental setup:
  - Camera placement and distance.
  - Background and lighting.
  - Object material and geometry.
  - Reference dimensions.
  - Number of repeated measurements.
  - Measurement procedure.
- Metrics:
  - Absolute error.
  - Relative error.
  - Mean and median deviation.
  - Standard deviation.
  - Repeatability.
  - Rate of invalid or unusable measurements.

#### 5.3.2 Results and interpretation

- Present results separately for different object categories and measurement conditions. Do not generalize a value measured on one object to all historical objects.
- Interpretation:
  - Conditions under which the camera is useful.
  - Conditions under which manual verification remains necessary.
  - Influence of material, distance, lighting and geometry.
  - Suitability for ArtAdmin's intended workflow.

### 5.4 Object re-identification evaluation [W]

Committed runs and reports: `docs/reid-evaluation/` (abo-furniture-120, improvement-study, twin-study, precision-study, residual-study, emgu-replacement). Every number in the thesis should point to one of these reports.

#### 5.4.1 Datasets, protocol and metrics

- Datasets:
  - `abo-furniture-120` (Amazon Berkeley Objects, CC BY 4.0): 120 furniture objects in 11 categories, 3 catalogue photos as gallery, 3 turntable photos (45°, 90°, 315°) as queries = 360 queries, plus 100 distractors.
  - Development/test split of the ABO sets.
  - Synthetic twin benchmark (identical objects with individual marks carried across views): 192 held-out queries.
  - Synthetic cluttered-query stress set (query objects pasted into room photos): 360 queries.
  - Training set for the re-ID head: 3,955 ABO objects disjoint from all evaluation sets.
  - Planned/open: real Stift St. Florian set (confusable objects, varied conditions, RGB-D subset), see checklist in the agent notes.
- Protocol: gallery/query split, open-set queries for rejection thresholds, entity-level grouping as in the UI.
- Metrics: rank-k / CMC (entity level), mAP and mINP (image level), MRR, top-1 precision per score band, expected calibration error (ECE), latency per query.

#### 5.4.2 Baseline comparison

- DINOv2 vs. HSV+LBP histogram vs. ORB vs. RootSIFT+RANSAC on ABO-120 (rank-1 78.9 % vs. 25.0 / 13.1 / 7.5 %; latency 39 ms vs. 4.5 / 697 / 3413 ms).
- Per-category and per-viewing-angle results (e.g. sofas weakest) and error analysis (same-category confusions vs. distractors).
- Emgu.CV vs. OpenCvSharp replacement: equivalence of results.

#### 5.4.3 Improvement studies

- Improvement study: 15 experiments; trim + letterbox (+ flip TTA) adopted, centroid fusion, query expansion and RootSIFT re-ranking rejected with reasons. Held-out rank-1 78.9 → 86.4 % (p = 0.0003).
- Precision study: learned projection head; held-out rank-1 85.8 → 93.6 % with twin stage (95.8 % head only), mAP 61.6 → 77.4 %, model compute ≈ 630 → ≈ 45 ms per query.
- Twin study: twins at chance level (27.6 %) with the global embedding; twin stage trade-off; with the head: 43.8 → 62.5 % right twin first.
- Residual study: object crop, query object isolation, calibrated score; cluttered queries 31.9 → 67.8 %, normal 93.6 → 94.4 % (not significant), ECE 0.029 → 0.021.
- Report non-significant and negative results as such.

#### 5.4.4 Score calibration and practical usability

- Calibration of the displayed score and the UI bands; reliability of "Excellent" on known vs. uncatalogued objects (open-set limitation).
- Role of manual confirmation by the user.
- Whether users understand the percentage (usability feedback, if collected).
- Cases where metadata or full-text search complements photo search.

### 5.5 System functionality and usability evaluation [H,W]

- Search and application functionality:
  - Search correctness.
  - Filtering and sorting.
  - API response behaviour.
  - Validation and error handling.
  - Authentication and authorization tests.
  - Media and measurement-data persistence.
  - Requirement coverage.
  - ArtPilot [W]:
    - Query accuracy and relevance of answers.
    - Quality of AI-prefilled forms (AI fill from photo and description).
    - Enforcement of the security requirements (no saving, user permissions, AI gate, model allow-list).
    - AI importer: import of a real collection spreadsheet / photo archive (records created, mapping errors, manual corrections needed, time saved vs. manual entry).
    - Sandbox and limits: behaviour on timeouts, oversized files, aborted runs.
    - Approval and draft-review workflow usability; correctness of accept/discard (nothing left behind, nothing visible before acceptance).
- Usability and workflow evaluation:
  - Selection and description of participants.
  - Moderated or unmoderated test method.
  - Use cases given to participants.
  - Task completion rate.
  - Critical and non-critical errors.
  - Observed misunderstandings.
  - Feedback and resulting improvements.
  

### 5.6 Performance and operational evaluation [H]

- Search latency.
- Image-processing latency.
- Measurement workflow latency.
- Resource consumption.
- Startup and deployment behaviour.
- Backup and recovery test results, if performed.

### 5.7 Lessons learned and future improvements [W,H]

- Technical knowledge gained.
- Experience with provenance modelling and cultural-heritage requirements.
- Experience with depth-camera measurement and experimental design.
- Experience with image similarity and threshold selection.
- Experience with frontend/backend integration.
- Experience with Git, issue tracking, code reviews and collaborative work.
- Experience with documentation and communication with the project partner.
- What would be done differently:
  - Decisions that could have been made earlier.
  - Assumptions that required revision.
  - Tests that should have been planned earlier.
  - Data or hardware limitations.
  - Improvements to project coordination and division of work.

### 5.8 Limitations and threats to validity [W]

- Limited number and diversity of test objects.
- Re-ID evaluated on public product photos (ABO furniture), not yet on Stift St. Florian objects; the re-ID head is trained on ABO, so the gain on museum objects is expected to be smaller.
- Twin and clutter sets are synthetic; read those numbers as a direction.
- RGB-D (depth-based foreground) is supported by the evaluator but not yet evaluated (ABO has no depth).
- Possible bias in the image dataset.
- Reference-measurement uncertainty.
- Dependence on environmental conditions.
- Limited generalizability of results.
- Dependence on third-party libraries, models and hardware.
- Difference between a prototype and production-grade collection software.

---

## 6. References, Literature and Figure Lists

This chapter follows the structure used in the provided example thesis, but the source quality requirements for ArtAdmin are stricter.

### 6.1 Scientific and technical references

Use a consistent citation style selected with the supervisor. Each entry should contain, where available:

- author or responsible organization;
- complete title;
- publication year;
- journal, conference, book or standard;
- publisher;
- DOI or stable official URL;
- access date for web-based documentation where required.

Priority sources include:

- official W3C PROV specifications;
- CIDOC and ICOM standards;
- LIDO documentation;
- official SPECTRUM documentation;
- peer-reviewed publications in cultural-heritage informatics;
- peer-reviewed depth-camera and 3D-measurement studies;
- IEEE, ACM, Springer, Elsevier and ISPRS publications;
- official Intel RealSense and librealsense documentation for implementation-specific facts.

Vendor documentation and project repositories are not peer-reviewed. They may be cited for API or hardware specifications, but this status should be made explicit.

### 6.2 Online sources and software documentation

- Official documentation for Angular, ASP.NET Core, PostgreSQL, Elasticsearch, Docker, Kubernetes and the selected identity provider.
- RealSense D456 documentation and librealsense repository.
- Only use online sources where they directly document a version-specific technical fact or standard.

### 6.3 Figure index

- Figure number.
- Caption.
- Page number.
- Source or author indication.

Figures created by the authors should be marked accordingly. Adapted figures require a source citation.

### 6.4 Table index

- Table number.
- Caption.
- Page number.

---

## Appendices

The appendices contain material that is important for verification but would interrupt the main argument.

### Appendix A – Decision matrices

- Provenance standards.
- Depth-camera and 3D-capture alternatives.
- Image-similarity methods.
- Search technologies.
- Deployment and authentication alternatives.

### Appendix B – Data model and standard mapping

- Complete entity-relationship diagram.
- Mapping to W3C PROV concepts.
- Mapping to CIDOC CRM and LIDO concepts where used.
- Controlled vocabularies and value definitions.

### Appendix C – API documentation

- OpenAPI extract or complete specification.
- Endpoint overview.
- Authentication requirements.
- Example request and response structures.

### Appendix D – System and deployment documentation

- Component and deployment diagrams.
- Container and orchestration configurations.
- CI/CD pipeline overview.
- Environment configuration description.

Do not include secrets, private keys or confidential credentials.

### Appendix E – Search and similarity configuration

- Search mappings.
- Similarity-index structure (`ResourceEmbeddings`, pgvector).
- Re-ID configuration (`ImageReIdentificationOptions`: preprocessing, twin-stage parameters, calibration knots).
- Full ablation and metric tables from `docs/reid-evaluation/`.
- Additional result examples.

### Appendix F – Measurement protocols and raw results

- Camera setup.
- Reference measurements.
- Environmental conditions.
- Repeated measurements.
- Raw depth-data references.
- Error calculations.

### Appendix G – Test cases and complete results

- Unit, integration and end-to-end test cases.
- Search tests.
- Image-similarity tests.
- Measurement tests.
- Usability-test protocols.

### Appendix H – User guide and interface screenshots

- Main workflows.
- User instructions.
- Validation and error messages.
- Screenshots with captions.

### Appendix I – Glossary and abbreviations

- Technical terms.
- Domain-specific cultural-heritage terminology.
- Abbreviations used in the thesis.

