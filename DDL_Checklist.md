## Thesis Roadmap Checklist

### Now → 2026.03.27 (First Draft)
- [x] Freeze the current baseline line:
  - CNN baseline
  - plain patch transformer
  - simple UI baseline
  - patch-memory decoder
- [x] Finalize the current experiment narrative
- [ ] More training of current patch-memory model to check the decoder
- [ ] **Define the transition from patch memory to UI memory**
- [ ] Write the first thesis draft:
  - **problem setting(3tokens definition: patch tokens -> UI tokens etc.)**
  - **decoder progress(memory + latent)**
  - preprocessing summary
  - baseline route
  - next structured model direction

---

### 2026.03.27 → 2026.04.10
- [ ] Implement the first coarse UI-memory decoder
- [ ] Keep the decoder framework aligned with the patch-memory version
- [ ] Verify that the UI-memory pipeline runs end-to-end
- [ ] Stabilize checkpoint saving and evaluation pipeline

---

### 2026.04.10 → 2026.04.24
- [ ] Improve the current coarse UI-memory decoder
- [ ] Refine the decoder definition around:
  - task token
  - fixation-history state
  - scene-task memory
  - prediction head
- [ ] Improving the current coarse UI mapping toward a more refined UI mapping(do it in parallel with decoder refinement)
- [ ] Check how mapping quality affects UI-memory modelling

---

### 2026.04.24 → 2026.05.04 (First Full Version)
- [ ] Produce the first full thesis version 
- [ ] Include:
  - baseline comparison
  - patch-memory decoder
  - **first UI-memory decoder results**
  - **discussion of mapping limitations**
- [ ] Keep refined UI mapping as an active core task
---

### 2026.05.04 → 2026.05.20 (Final Thesis + Code)
- [ ] Finalize the structured UI-memory model
- [ ] Improve and verify refined UI mapping
- [ ] Compare coarse vs refined UI mapping under the same decoder framework
- [ ] Finalize evaluation metrics, tables, and figures
- [ ] Clean code, configs, checkpoints, and scripts
- [ ] Finish submission package

---

## Fixed Main Route

- [x] CNN baseline → validate basic task learnability
- [x] Plain patch transformer → validate natural patch-token representation
- [x] Simple UI baseline → validate coarse UI-token signal
- [x] Patch-memory decoder → validate explicit decoder-style structure
- [ ] Coarse UI-memory decoder → transfer the decoder framework into UI memory space
- [ ] Refined UI mapping → improve the UI representation itself
- [ ] Refined UI-memory decoder comparison → validate whether better UI mapping improves the same model framework

---

## Current Principle

- Keep the decoder structure as consistent as possible across patch memory and UI memory
- Treat coarse UI mapping as a temporary transition step
- Treat refined UI mapping as a required next-stage task
- Keep evaluation and checkpoint logic consistent across all main experiments
