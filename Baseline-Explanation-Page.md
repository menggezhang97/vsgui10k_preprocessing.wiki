# Baselines

We currently use four baselines, moving progressively from raw image space to structure-aware scene modelling:
- **CNN image baseline**
- **Plain natural patch transformer**
- **Simple UI-sequence baseline**
- **Patch-memory decoder baseline**


## Natural Patch Baseline Comparison
| Aspect | Plain Patch Transformer | Patch-Memory Decoder |
|---|---|---|
| **Input** | image + history + cue | image + history + cue |
| **Task / Cue** | `cue_id -> cue embedding -> task token` | `cue_id -> cue embedding -> task token` |
| **Image branch** | `image -> ViT patch embed -> patch tokens` | `image -> ViT patch embed -> patch tokens -> memory MLP -> task-conditioned memory -> memory transformer -> patch memory` |
| **History branch** | `history -> 2-layer MLP -> history tokens` | `history -> 2-layer MLP -> positional embedding -> masked history transformer -> history query sequence` |
| **Fusion style** | `cue token + history tokens + patch tokens -> concatenation` | `task-conditioned + history query sequence -> cross-attend -> scene-task memory` |
| **Main interaction** | `shared transformer encoder fusion` | `explicit cross-attention (query = history, key/value = patch memory)` |
| **State representation** | no explicit search state | explicit updated search state after cross-attention |
| **Readout** | take fused cue token output | pool attended history sequence into search state |
| **Prediction head** | `fused cue token -> MLP head -> pred_xy` | `updated search state -> MLP head -> pred_xy` |
| **Architecture type** | simple encoder-only fusion | decoder-style structured interaction |
| **Pred_xy Formula**| Head( Encoder( [cue ; history ; patches] )[cue_position] )| Head( Encoder( [cue ; history ; patches] )[cue_position] )|

## Roles of each baseline
**CNN baseline**  
Uses the full GUI image, fixation history, and cue to predict the next fixation.  
Its role is to confirm that the task is learnable from image + history + task condition.

**Plain patch transformer**  
Replaces the global image feature with natural patch tokens.  
Its role is to validate that tokenized visual representation is stronger than a single global image feature.

**Simple UI-sequence baseline**  
Maps fixation history into coarse UI tokens using the current segmentation-based UI mapping, and predicts the next UI token.  
Its role is to show that even a coarse UI abstraction already contains useful structural signal. But the limitation of missing global UI mapping and selection of ONLY fixation-hitting UI elements shows clear overfitting. 

**Patch-memory decoder baseline**  
Keeps the same patch-level image input as the plain patch baseline, but changes the internal structure to a more explicit decoder-style search model with scene memory, history state, and cross-attention. (A quite simple implement as the approach diagram)
Its role is to validate the architectural direction of the final model before replacing patch memory with UI-element memory.

## Current route
1. **CNN baseline** → validate basic task learnability  
2. **Plain patch transformer** → validate patch-token scene representation  
3. **Simple UI baseline** → validate coarse UI-token abstraction  
4. **Patch-memory decoder** → validate the decoder-style structured architecture  

## Eval-comparation-list

| Model | Norm Mean ↓ | Norm Median ↓ | Pixel Mean ↓ | Pixel Median ↓ | Hit@1.0 ↑ | Hit@1.5 ↑ | Hit@2.0 ↑ | Hit@3.0 ↑ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CNN baseline | 0.2281 | 0.1902 | 154.04 | 127.74 | 0.0314 | 0.0587 | 0.0850 | 0.1337 |
| Plain patch transformer | **0.2251** | **0.1813** | **151.51** | **120.97** | 0.0366 | 0.0646 | **0.0951** | **0.1449** |
| Decoder-single | 0.2353 | 0.1983 | 159.22 | 128.19 | 0.0340 | 0.0619 | 0.0894 | 0.1433 |
| Current decoder (best_loss) | 0.2298 | 0.1920 | 155.04 | 128.19 | 0.0365 | 0.0634 | 0.0926 | 0.1422 |
| Current decoder (best_dist) | 0.2287 | 0.1899 | 154.72 | 127.25 | **0.0369** | **0.0666** | 0.0944 | 0.1404 |

## Next steps, divide by task

### Core Training Preparation: 
- keep the decoder structure,
- replace natural patch memory with coarse UI memory,
- and later compare coarse vs refined UI mapping under the same framework,
### Core Training: 
- refine decoder formula definition including 3 tokens and memory + latent search state,
- implement prediction head based on UI element and build the generator,
- fix evaluation metric, store robust and possible results,
### After Work:
- block same inputs and test different models(modern generative + sequential search models),
- implement visualization/state of showing the results. 