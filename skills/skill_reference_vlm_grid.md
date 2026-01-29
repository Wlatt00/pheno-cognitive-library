---
id: detect_reference_vlm_grid
name: Reference Measurement via VLM & Grid Overlay
description: Locates and measures a reference object (pot, tag) in pixels using a VLM to interpret a semantic map with an overlaid numbered grid.
required_tools: [cv_canny_edge, cv_grid_overlay, vlm_spatial_locator, vlm_judge_box, cv_draw_box]
---

# PROTOCOL

1. > ACTION: PREPARE_SEMANTIC_MAP
   - Input: Raw_Image, Plant_Mask, Target_Object_Type (from context)
   # Remove the plant to avoid distracting the VLM
   - Image_No_Plant = Apply_Inverse_Mask(Raw_Image, Plant_Mask)
   # Extract edges of remaining objects
   - Edge_Map = Apply_Canny_Edge(Image_No_Plant)

2. > ACTION: CREATE_GRID_COMPOSITE
   # Create image for AI: Edges + Numbered Grid
   - Composite_Image = Overlay_Numbered_Grid(Edge_Map, Grid_Size=50px)

3. > LOOP: BOX_REFINEMENT_LOOP (Max 3 iterations)

   # Step A: The VLM "Spotter" finds rough coordinates
   A. > INTERACTION: VLM_SPATIAL_LOCATOR
      - Input: Composite_Image, Target_Object_Type
      - Prompt: "Locate the object '{Target_Object_Type}'. Tell me the min/max grid numbers for X and Y that roughly contain it."
      - Output -> Coords_Grid (e.g., X: 4-8, Y: 12-15) -> Convert to Pixel Box (Candidate_Box)

   # Step B: Draw and Ask the Judge
   B. > ACTION: DRAW_PROOF
      - Proof_Image = Draw_Bounding_Box(Raw_Image, Candidate_Box, Color=Blue)
   
   C. > EVALUATION: VLM_JUDGE_BOX
      - Input: Proof_Image, Target_Object_Type
      - Prompt: "Does the blue box ENTIRELY and TIGHTLY contain the object '{Target_Object_Type}'? 
                 Is it too loose? Does it cut a part of it? Is it perfect?"
      - Output -> Judgement: [Too_Loose, Cuts_Object, Perfect]

   # Step C: Adjustment
   D. ? DECISION: REFINE_OR_BREAK
      - IF Judgement == "Perfect": -> BREAK LOOP
      - IF Judgement == "Too_Loose": -> ACTION: SHRINK_BOX (10%) and repeat.
      - IF Judgement == "Cuts_Object": -> ACTION: EXPAND_BOX (10%) and repeat.

4. > ACTION: DETERMINE_DIMENSION
   - Final_Box = (xmin, ymin, xmax, ymax)
   - Calculate: width_px = xmax - xmin
   - Calculate: height_px = ymax - ymin

   ? DECISION: SELECT_RELEVANT_DIMENSION
     - IF Target_Object_Type IN ["Pot", "Spherical Marker"]:
       # For round/square objects, take max or average for robustness
       -> RETURN {dimension: "average_diameter", value: Max(width_px, height_px)}
     - IF Target_Object_Type == "Tag" (assuming horizontal orientation):
       -> RETURN {dimension: "width", value: width_px}
