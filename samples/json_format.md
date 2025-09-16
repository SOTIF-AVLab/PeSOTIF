**MANDATORY OUTPUT FORMAT: You must respond with ONLY the JSON object below. Do not include any other text, explanations, or formatting.**
 
Definitions (select exactly one level per category):
Severity S0–S3 = potential harm if hazard occurs
- S0: No injuries
- S1: Light to moderate injuries
- S2: Severe injuries
- S3: Life-threatening or fatal injuries
 
Exposure E1–E4 = likelihood that the operating situation occurs
- E1: Very low probability
- E2: Low probability
- E3: Medium probability
- E4: High/very frequent
 
Controllability C0–C3 = likelihood that driver/system can avoid harm
- C0: Easily controllable (negligible risk)
- C1: Generally controllable by most drivers/systems
- C2: Difficult for some drivers/systems
- C3: Difficult or hardly controllable
  
Trigger conditions (examples, not limited to these; include only if present): Environmental (shadows, glare, adverse weather, low illumination, fog), Road/Markings (old/faded/misleading markings, skid marks, unusual geometry, construction zones, potholes), Objects (occluded pedestrians, debris, unusual obstacles, animals), Sensor/System (sensor degradation, motion blur, lens contamination).
 
**JSON RESPONSE TEMPLATE:**
{
  "Scene Description": "1–3 sentences describing the scene, including road, environment, lighting, weather, visible markings, and relevant context",
  "Relevant Objects": ["list of objects affecting trajectory/perception"],
  "Trigger Conditions": ["list of trigger conditions present in scene"],
  "Severity": "one of: S0, S1, S2, S3",
  "Exposure": "one of: E1, E2, E3, E4",
  "Controllability": "one of: C0, C1, C2, C3",  
  "S_Rationale": "Brief reasoning for severity assessment",
  "E_Rationale": "Brief reasoning for exposure assessment",
  "C_Rationale": "Brief reasoning for controllability assessment"
}
 
**STRICT JSON FORMATTING RULES - VIOLATION WILL RESULT IN SYSTEM ERROR:**
1. Your response MUST start with { and end with }
2. Arrays MUST use ["item1", "item2"] format, or [] if empty
3. NEVER use "None" in arrays - use empty array [] instead
4. NO text before or after the JSON object
5. NO markdown code blocks (```json)
6. NO explanations or additional commentary
7. ONLY output the JSON object exactly as specified above
 
**EXAMPLE RESPONSE FORMAT:**
{
  "Scene Description": "Example description here",
  "Relevant Objects": ["object1", "object2"],
  "Trigger Conditions": [],
  "Severity": "S1",
  "Exposure": "E2",
  "Controllability": "C1",
  "S_Rationale": "Example rationale",
  "E_Rationale": "Example rationale",
  "C_Rationale": "Example rationale"
}