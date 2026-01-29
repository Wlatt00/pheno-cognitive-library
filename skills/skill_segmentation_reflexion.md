---
id: adaptive_segmentation_reflexion
name: Visual Feedback Segmentation Loop
description: Isolates the plant subject from the background by iteratively optimizing color thresholds and morphological cleaning based on VLM judgment.
required_tools: [cv_thresholding, cv_morphology, vlm_judge_overlay]
---

# PROTOCOL

1. > ACTION: INITIALIZE_PARAMS
   - Strategy: Hybrid (ExG + HSV constraints)
   - Current_Thresholds: {H_range: [25, 85], S_min: 45}
   - Current_Morphology: {Kernel_Size: 3, Operation: "OPEN"} # Start with soft cleaning

2. > LOOP: OPTIMIZATION_CYCLE (Max 4 iterations)
   
   # Step 1: Generate and Clean
   A. > ACTION: GENERATE_CANDIDATE_MASK
      - Raw_Mask = Apply_Thresholds(Input_Image, Current_Thresholds)
      - Clean_Mask = Apply_Morphology(Raw_Mask, Current_Morphology)
      
   # Step 2: Create Visual Proof for the Judge
   B. > ACTION: CREATE_JUDGEMENT_OVERLAY
      - Composite_Image = Overlay Semi-Transparent Red Mask (Clean_Mask) on Original RGB Image.
      
   # Step 3: The Visual Judge (VLM)
   C. > EVALUATION: VLM_JUDGE_AGENT
      - Input: Composite_Image
      - Prompt: "You are an expert plant scientist. Look at the red overlay. 
                 1. DO I SEE NOISE? (Scattered red dots where there is no plant).
                 2. DO I SEE EROSION? (The mask is smaller than the real leaf or holes appear inside).
                 3. DO I SEE MISSED PARTS? (Entire leaves are not covered by the mask).
                 Required Output: {Score: 0-10, Primary_Error: [Noise, Erosion, Missed, None]}"
   
   # Step 4: Parameter Tuning (Reflexion)
   D. ? DECISION: TUNE_PARAMETERS
      - IF Score > 8.5: -> BREAK LOOP (Good Result)
      
      - IF Primary_Error == "Noise":
        -> ACTION: INCREASE_MORPHOLOGY (Kernel_Size += 2) # Increase cleaning strength
      - IF Primary_Error == "Erosion":
        -> ACTION: DECREASE_MORPHOLOGY (Kernel_Size = 3) AND RELAX_THRESHOLDS (S_min -= 5)
      - IF Primary_Error == "Missed":
        -> ACTION: WIDEN_THRESHOLDS (H_range expand by 5)

3. > ACTION: FINALIZE
   - RETURN Clean_Mask (from last successful iteration)
