It's used to show all important records and operations that are done. 
Here is the preprocessing-step-filter-list: 
## Preprocessing Data Curation Log

| Step | Operation | Data Affected | Removed / Filtered | Remaining Data | Notes |
|-----|-----------|--------------|--------------------|---------------|------|
| 1 | Raw fixation loading | All fixation samples | None | Raw fixation dataset | Original eye-tracking records |
| 2 | Fixation quality filtering | Fixations | Invalid gaze samples | 248,046 fixations | Conditions: `FPOGV=1`, `BPOGV=1`, `FPOGD ≥ 0.08` |
| 3 | Trial reconstruction | Fixations grouped by `(pid, img_name, tgt_id, cue, absent)` | None | All trials reconstructed | Each group forms one search task |
| 4 | Fixation–target join validation | Trial keys | None | Join rate = 1.0 (1717/1717) | Every fixation trial matches a target annotation |
| 5 | Phase separation | Fixations | Non-search fixations ignored for model input | Search phase retained | Validation phase kept for evaluation |
| 6 | Coordinate normalization | Fixations | None | All coordinates converted to segmentation space | `raw_scaled → pixel → segmentation` |
| 7 | Out-of-bound coordinate handling | Fixations | No removal | Coordinates clamped to valid range | Search OOB = 10.7%, Validation OOB = 23.8% |
| 8 | Segmentation component filtering | UI components | Background / fullscreen image / tiny components | Filtered UI element set | Removes segmentation noise |
| 9 | Fixation → UI mapping | Fixations | Some remain unmapped | Mapping coverage recorded | Search: inside 64.5%, nearest 22.6%, none 12.9% |
| 10 | Validation fixation mapping | Fixations | Some remain unmapped | Mapping coverage recorded | Validation: inside 52.5%, nearest 27.5%, none 19.9% |
| 11 | Trial structure validation | Trials | None | All trials valid | No issues detected |
| 12 | Target bbox validation | Trials | None | All bbox valid | No invalid bounding boxes |
| 13 | Coordinate consistency check | Fixations | None | All coordinates consistent | No transformation errors |
| 14 | UI reference validation | Fixations | None | 132,788 mapped fixations checked | No reference inconsistencies |
| 15 | Final dataset export | Trials | Invalid or incomplete trials excluded earlier | **9,394 trials** | Final structured dataset |