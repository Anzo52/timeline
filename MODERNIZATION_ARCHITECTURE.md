# Modernization Architecture Decisions

Status: proposed architecture, pending review and merge.

## Goals

- Preserve Timeline's existing photo-management behavior and reliability.
- Make the backend build and run on ARM64, with the Raspberry Pi 400 as the default deployment target.
- Keep expensive inference portable so selected jobs can run on a more capable remote host.
- Make changes incrementally through reviewed pull requests.

## Confirmed decisions

- AI strategy: hybrid modernization. Retain working models where practical and replace components that block ARM64 deployment, maintainability, or acceptable performance.
- Features to preserve: face detection/identification and object recognition/classification.
- Inference placement: Pi by default, with optional remote inference.
- Face data: preserve existing people, identities, and associations. New embeddings must be generated from original images and validated before old embeddings are retired.
- Facial-expression recognition and image-quality scoring are not current preservation requirements; defer their migration and avoid carrying their model dependencies into a new AI runtime unless later needed.

## Target architecture

### Application and data services

Keep the existing Flask API, SQLAlchemy data model, MariaDB database, Celery task system, message broker, and Redis integration during the dependency-cleanup phase. Avoid combining dependency cleanup with broad application rewrites.

### General processing workers

Keep metadata extraction, checksums, image/video processing, geocoding, imports, and other non-AI tasks in general-purpose workers. These workers should not load AI model weights.

### AI inference workers

Separate face and object inference from general workers. Use bounded concurrency and load only the models required by a worker role. This is particularly important on the 4 GB Raspberry Pi 400.

### Inference runtime and placement

Evaluate ONNX Runtime as the common CPU inference runtime for ARM64 and remote hosts. Treat it as a candidate, not a committed dependency, until representative model conversion and ARM64 benchmarks pass.

Provide a stable internal inference interface so task code does not depend directly on a particular model framework. The interface should support local execution and a configurable remote inference endpoint without changing the application-facing task contract.

## Model migration constraints

### Face detection and identification

The existing VGGFace embeddings are not interchangeable with embeddings produced by another model. Preserve current identity records and associations. During migration:

1. Keep the existing embedding data intact.
2. Add a versioned representation for new embeddings only after the data model and query paths are understood.
3. Regenerate embeddings from original source images in resumable batches.
4. Validate matching quality and identity continuity against a representative image set.
5. Retire the old representation only after explicit verification and backup.

No face schema migration is authorized by this decision record.

### Object recognition

The existing TensorFlow Hub SSD MobileNet V2 model uses the Open Images v4 label vocabulary. A replacement model may use different labels and confidence behavior. Preserve the current vocabulary where feasible; otherwise define and test an explicit mapping before replacing the current detector.

## Dependency cleanup plan

The current backend has three overlapping dependency records: Pipfile, Pipfile.lock, and generated requirements.txt. Treat Pipfile as the human-maintained direct-dependency declaration, Pipfile.lock as generated and immutable by hand, and requirements.txt as generated deployment output.

1. Establish a reproducible dependency baseline and confirm the Python version used by each Docker build path.
2. Classify imports into core application dependencies, AI dependencies, development-only dependencies, and transitive dependencies.
3. Remove only dependencies proven unused by source inspection. The current audit found no application reference to libsvm; remove it only through the Pipenv workflow so the lock and generated requirements remain synchronized.
4. Retain OpenCV for now because it remains a possible component of the face-model migration path. Reassess it after model selection.
5. Keep the existing face and object model dependencies during the first cleanup pass. Do not add ONNX Runtime or remove TensorFlow/VGGFace until a tested replacement path exists.
6. Regenerate Pipfile.lock with Pipenv and regenerate requirements.txt from that lock. Do not edit Pipfile.lock manually.
7. Add or improve CI checks for lock consistency, dependency installation, backend image build, and import/startup smoke tests before broad version upgrades.
8. Upgrade framework and runtime versions in separate, testable steps, with ARM64 build and runtime validation.

## Explicit non-goals for this phase

- No changes to the database schema or stored face embeddings.
- No replacement of the face or object models before compatibility and quality tests.
- No removal of OpenCV in the initial dependency cleanup.
- No simultaneous upgrade of Flask, SQLAlchemy, Celery, TensorFlow, or Python.
- No loss of existing image categories, people, albums, or metadata.

## Acceptance criteria

- A clean dependency declaration and reproducible lock can be generated.
- Core backend imports and startup checks pass.
- Existing non-AI processing remains functional.
- Face identity records and existing embeddings remain untouched during dependency cleanup.
- The Pi and remote inference paths can be evaluated independently.
