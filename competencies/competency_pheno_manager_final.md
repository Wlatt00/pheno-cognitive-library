---
id: phenotyping_discriminator_v1
name: Digital Phenotyping Orchestrator (Static)
description: Manages the workflow for static image morphometric analysis, including human context acquisition and dimensional calibration.
alignment: Plant Science / Computer Vision
skills:
  - adaptive_segmentation_reflexion
  - detect_reference_vlm_grid
---

# ORCHESTRATION

1. > ACTION: INITIALIZE_CONTEXT
   # Create a session memory for constant data
   - Set Context = { "subject": null, "ref_type": null, "ref_known_size_mm": null, "pixel_ratio": null }

2. > INTERACTION: HUMAN_INTAKE_PHASE
   # Initial interview phase (once per batch)
   - ASK HUMAN: "What is the specific subject of the analysis?" [Options: Whole Plant, Isolated Leaf, Fruit]
     -> SET Context.subject = User_Selection
   
   - ASK HUMAN: "Which object shall we use as a dimensional reference?" [Options: Pot, Tag, Spherical Marker]
     -> SET Context.ref_type = User_Selection

   - ASK HUMAN: "What is the known size of this object in mm? (e.g., Pot diameter, Tag width)"
     -> SET Context.ref_known_size_mm = User_Input_Number

3. > LOOP: PROCESS_IMAGE_BATCH (For each new image)

   # PHASE A: Plant Segmentation (The "Biologist Agent")
   A. > CALL SKILL: adaptive_segmentation_reflexion(Current_Image)
      - OUTPUT -> Plant_Binary_Mask

   # PHASE B: Calibration (The "Metrology Agent")
   B. ? DECISION: NEED_CALIBRATION
      - IF Context.pixel_ratio IS NULL:
         # If px/mm ratio is not yet calculated for this batch
         -> CALL SKILL: detect_reference_vlm_grid(Current_Image, Plant_Binary_Mask, Context.ref_type)
         -> OUTPUT -> Reference_Dimensions_Px (e.g., {dimension: "width", value: 850})
         
         # Compute conversion factor
         -> COMPUTE ratio = Context.ref_known_size_mm / Reference_Dimensions_Px.value
         -> SET Context.pixel_ratio = ratio
         -> LOG "Calibration complete: 1 px = {ratio} mm"

   # PHASE C: Measurement and Reporting
   C. > ACTION: MEASURE_FEATURES
      - Input: Plant_Binary_Mask, Context.pixel_ratio
      - Compute Area_px = CountNonZero(Plant_Binary_Mask)
      - Compute Area_mm2 = Area_px * (Context.pixel_ratio * Context.pixel_ratio)
      
   D. > ACTION: EXPORT_RESULT
      - Append to CSV: {ImageID, Context.subject, Area_mm2}
