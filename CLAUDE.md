# CLAUDE.md - AI Assistant Guide for Scrubtitles

## Project Overview

**Scrubtitles** is a Python-based computer vision tool that removes embedded subtitles from videos and images using OpenCV and image processing techniques. The tool achieves approximately 90-95% subtitle removal with minimal distortion.

- **Language**: Python 3
- **License**: MIT License (Copyright 2020 Liam Keane)
- **Primary Dependencies**: OpenCV (cv2), NumPy, pytesseract

## Repository Structure

```
/home/user/Scrubtitles/
├── RemoveSubtitles.py      # Single image subtitle removal script
├── VideoTextRemover.py     # Video subtitle removal script
├── ExampleImages/          # Before/after example images
│   ├── ExampleOne.jpg
│   └── ExampleTwo.jpg
├── README.md               # User-facing documentation
├── LICENSE                 # MIT License
└── .gitattributes
```

## Core Scripts

### 1. RemoveSubtitles.py
**Purpose**: Remove subtitles from a single image

**Key Parameters** (Lines 9-10):
- `img`: Path to input image (default: `'image.jpg'`)

**Algorithm Flow**:
1. Load image with OpenCV
2. Create empty mask matching image dimensions
3. Convert to grayscale and apply binary threshold (240 threshold)
4. Apply morphological operations (closing, dilation) with 7x5 kernel
5. Find contours and select largest (assumed to be subtitle region)
6. Create refined mask with erosion and gaussian blur
7. Inpaint masked region using TELEA algorithm
8. Display all processing stages

**Output**: Displays 4 windows showing original, b&w, mask, and cleaned images

### 2. VideoTextRemover.py
**Purpose**: Process entire video to remove subtitles from all frames

**Key Configuration** (Lines 10-11):
- `dir`: Video directory path (default: `'C:/Videos/'`)
- `video_name`: Input video filename (default: `'input.mp4'`)

**Algorithm Flow**:
1. Create/verify `Temp` subdirectory for frame storage
2. Extract and process each frame:
   - Apply same subtitle detection as RemoveSubtitles.py (5x5 kernel instead of 7x5)
   - Save cleaned frames to Temp folder
3. Reassemble frames into output video (`output.avi`)
4. Clean up and report execution time

**Key Functions**:
- `sortedproper(l)` (Lines 14-17): Alphanumeric sorting for frame ordering

## Core Algorithm Details

### Subtitle Detection & Removal Process

**Common Pattern** (used in both scripts):

1. **Preprocessing** (Lines 15-19 in RemoveSubtitles.py):
   ```python
   recogImg = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
   recogImg = cv2.threshold(recogImg, 240, 255, cv2.THRESH_BINARY)[1]
   kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (7,5))
   recogImg = cv2.morphologyEx(recogImg, cv2.MORPH_CLOSE, kernel)
   recogImg = cv2.dilate(recogImg, kernel, iterations=3)
   ```

2. **Contour Detection** (Lines 20-24):
   - Find all external contours
   - Select largest contour (assumed to be subtitle block)
   - Extract bounding rectangle

3. **Mask Refinement** (Lines 26-29):
   - Apply erosion to reduce mask size
   - Apply Gaussian blur for smooth edges

4. **Inpainting** (Line 31):
   - Use cv2.INPAINT_TELEA algorithm with radius 3
   - Reconstructs removed region based on surrounding pixels

### Key Parameters & Magic Numbers

| Parameter | Value | Location | Purpose |
|-----------|-------|----------|---------|
| Threshold | 240 | Both scripts | Brightness threshold for text detection |
| Kernel (image) | (7,5) | RemoveSubtitles.py:17 | Morphological structuring element |
| Kernel (video) | (5,5) | VideoTextRemover.py:49 | Smaller kernel for video processing |
| Dilation iterations | 3 | Both scripts | Expand detected text regions |
| Erosion iterations | 1 | Both scripts | Refine mask boundaries |
| Gaussian blur | (3,3) | Both scripts | Smooth mask edges |
| Inpaint radius | 3 | Both scripts | Reconstruction radius |

## Development Workflows

### Making Changes to Processing Algorithm

1. **Always test on RemoveSubtitles.py first**:
   - Faster iteration cycle (single image)
   - Visual feedback via cv2.imshow windows
   - Can verify each processing stage

2. **Key areas for tuning**:
   - Threshold value (line 16/48): Adjust for different subtitle brightness
   - Kernel size: Affects text region connectivity
   - Dilation/erosion iterations: Balance between coverage and precision

3. **When modifying VideoTextRemover.py**:
   - Be aware of performance implications (runs on every frame)
   - Test with short video clips first
   - Consider frame rate and resolution impact

### Testing Methodology

Since this is a visual processing tool with no automated tests:

1. **Visual Inspection Required**:
   - For images: Check all cv2.imshow outputs
   - For videos: Sample random frames from output
   - Compare against example images in ExampleImages/

2. **Common Issues to Check**:
   - Over-removal: Non-subtitle areas being masked
   - Under-removal: Subtitle remnants remaining
   - Distortion: Excessive blurring or artifacts
   - False positives: Other text being removed

3. **Test Cases to Consider**:
   - Different subtitle colors (white, yellow, etc.)
   - Various background scenes (bright, dark, high contrast)
   - Subtitle positions (bottom, top, center)
   - Multi-line subtitles

## Code Conventions & Patterns

### Style Guidelines

1. **Comments**: Minimal but clear section headers (e.g., `#Main Process`)
2. **Variable naming**:
   - Descriptive: `cleanedImg`, `recogImg`, `frame_counter`
   - No abbreviations except standard CV terms (img, vid)
3. **Imports**: Grouped at top with common aliases (cv2, np, pt)
4. **User configuration**: Clearly marked at top of scripts with comments

### Dependencies & Imports

**Required packages**:
```python
import cv2              # OpenCV for image processing
import numpy as np      # Array operations
import os               # File/directory operations
import re               # Regex (VideoTextRemover only)
import time             # Execution timing (VideoTextRemover only)
import pytesseract      # Currently imported but not used
```

**Note**: pytesseract is imported but no longer used (removed in commit 23a3ec5). Consider removing these imports in future updates.

### Path Handling

- **Current approach**: Hardcoded paths in script variables
- **Windows-style paths**: `'C:/Videos/'` in VideoTextRemover.py
- **For cross-platform**: Consider using `os.path.join()` and relative paths
- **User workflow**: Users manually edit script before running

## Common Modifications & Extensions

### Frequently Requested Changes

1. **Command-line arguments**:
   - Replace hardcoded paths with argparse
   - Allow configuration without editing script

2. **Batch processing**:
   - Process multiple images in a folder
   - Handle various video formats

3. **Parameter tuning**:
   - Make threshold, kernel size configurable
   - Auto-detect optimal parameters

4. **Performance optimization**:
   - Multiprocessing for video frames
   - Reduce memory footprint in VideoTextRemover.py

5. **Output options**:
   - Custom output filenames
   - Multiple output formats
   - Quality/compression settings

### Areas Requiring Careful Attention

1. **Memory management in VideoTextRemover.py**:
   - Line 38-68: Entire video processed frame-by-frame
   - Large videos may exhaust disk space in Temp folder
   - Consider adding cleanup or streaming approach

2. **Video codec handling**:
   - Line 72: Uses codec 0 (uncompressed AVI)
   - Results in very large output files
   - Consider supporting modern codecs (H.264, H.265)

3. **Error handling**:
   - Minimal error checking currently
   - Add validation for: file existence, valid video format, write permissions

4. **Mask edge cases**:
   - Line 63-64: Shape check added for safety
   - Ensure mask is always single-channel before inpainting

## Git Workflow & Branch Strategy

### Current Branch
- Working on: `claude/add-claude-documentation-wR3eb`
- Always develop on Claude-specific branches (format: `claude/*-<sessionId>`)

### Recent Commit Patterns
- Descriptive messages: "Added Examples to Readme", "Easier Variables"
- Small, focused commits
- License and documentation updates in separate commits

### When Making Changes

1. **Commit messages**: Keep clear and concise (follow existing pattern)
2. **Push changes**: Use `git push -u origin claude/add-claude-documentation-wR3eb`
3. **Branch naming**: Must start with `claude/` for automated workflows

## Performance Characteristics

### RemoveSubtitles.py
- **Speed**: Near-instant for typical images (<1 second)
- **Memory**: Proportional to image size (3x image size for mask operations)

### VideoTextRemover.py
- **Speed**: Depends on video length, resolution, and frame rate
  - Typical: ~1-2 seconds per frame
  - Example: 1-minute 30fps video = ~1800 frames = ~30-60 minutes
- **Memory**: Disk-intensive (stores all frames as JPEGs in Temp/)
- **Output size**: Uncompressed AVI (very large, 10-100x input size)

## Future Improvement Ideas

1. **Machine Learning Approach**:
   - Train model to detect subtitle regions more accurately
   - Handle styled subtitles (outlines, shadows)

2. **Configuration File**:
   - JSON/YAML for algorithm parameters
   - Presets for different subtitle types

3. **GUI Interface**:
   - Preview before/after
   - Interactive parameter tuning
   - Progress bars for video processing

4. **Advanced Inpainting**:
   - Deep learning-based inpainting (e.g., LaMa, DeepFillv2)
   - Better handling of complex backgrounds

5. **Subtitle Detection Improvements**:
   - Multi-region detection (multiple subtitle blocks)
   - Handle non-bottom subtitles
   - Color-based detection in addition to brightness

## Key Files to Read Before Making Changes

1. **Always read**: The specific script you're modifying (RemoveSubtitles.py or VideoTextRemover.py)
2. **For algorithm changes**: Study both scripts to maintain consistency
3. **For documentation**: README.md to ensure user-facing docs stay aligned
4. **For examples**: Check ExampleImages/ to understand expected quality

## Quick Reference: Common Tasks

| Task | Steps |
|------|-------|
| Fix image processing | Edit RemoveSubtitles.py, test with sample image |
| Fix video processing | Edit VideoTextRemover.py, ensure Temp/ folder handling is correct |
| Add new feature | Consider impact on both scripts, update README.md |
| Change defaults | Update hardcoded values at top of scripts (lines 10-11) |
| Add error handling | Check file operations, video capture, and directory creation |
| Optimize performance | Focus on VideoTextRemover.py frame loop (lines 38-68) |

## Important Notes for AI Assistants

1. **No test suite exists**: All testing must be manual/visual
2. **User edits scripts directly**: This is the intended workflow, not a bug
3. **Performance matters**: Video processing is slow; be mindful of algorithmic complexity
4. **OpenCV version**: Assume modern OpenCV (3.x or 4.x), test compatibility if changing API calls
5. **Cross-platform**: Current code has Windows path assumptions, consider portability
6. **Temp folder**: Always ensure cleanup or warn users about disk space

---

*This documentation was generated for AI assistants to understand and work with the Scrubtitles codebase effectively. Last updated: 2026-01-09*
