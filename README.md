# ifra-gpt
This test library helps new and intermediate perfumers explore, build, and check fragrance formulation.Library Overview 
Open with 3–5 plain-language sentences that state:

This open library helps new and intermediate perfumers explore, build, and check fragrance formulation.
It finds materials that match a target scent profile, suggests alternative chemicals, and flags pairs that work well or clash.
Each material comes with a simple “info card” covering IFRA limits and links, shelf life and storage, SDS links, and basics like volatility, solubility, stability, phototoxicity, and common allergens.
It will also run a simple formulation check to see whether it meets IFRA rules for fine fragrance concentrations.

Who it’s for: new and intermediate perfumers who want faster, clearer paths from idea to compliant formula.
What it does:
	• Chem-Scent Profiler: translates scent goals (e.g., woodsy, ozonic, floral, musky) into specific, purchasable materials for the layperson.
	• Chem-Card Generator: builds an info card for each material—use, storage, handling, IFRA limits, shelf life, and SDS links so research isn’t a scavenger hunt. Works as a placeholder until supplier-specific docs are available.
	• IFRA Calculator: checks a draft formulation against IFRA category limits, flags likely allergens, and suggests adjustments.
In short, the library streamlines the whole workflow: choose viable materials, gather the critical facts, and verify compliance.

First-run path: Look for a scent profile, pull up 3 or 4 compatible chemicals, investigate their chem cards, and export them.  Formulate your scent (the hard part!!) and identify concentrations for your chemicals.  Upload your formulation after you have mastered your accord or fragrance to ensure it falls into IFRA limits and adjust as needed. 

GPT Profiles
Chem-Scent Profiler: translates scent goals (e.g., woodsy, ozonic, floral, musky) into specific, purchasable materials for the layperson.
	Inputs: Scent or flavor profile, CAS Number, Common Chemical Name
	Outputs: A helpful index of chemicals and descriptor set corroborated against IFRA, PubCHEM, and Pherobase.  
The format will be common name, CAS Number, Common Synonyms, and scent profile.  Entries will be annotated with links to source materials.  Output will be limited to 10 entries unless more options are requested.
	Connections: This is an exploratory tool that is used to initially identify a chemical for a novice or when exploring the use of a new chemical.  It would be the first stop in the chain for a novice perfumer.
	Link: https://chatgpt.com/g/g-68cf02b5c1048191aa5b5af9390a2353-chem-scent-profiler

Chem-Card Generator: builds an info card for each material—use, storage, handling, IFRA limits, shelf life, and SDS links so research isn’t a scavenger hunt. Prepares an export for formulation checks later on.
	Inputs: Common Chemical Name or CAS Number
	Outputs: A formatted card listing out the properties of the chemical including CAS Number, Common Names and Common Synonyms, IFRA limits and link to citation, Link to SDS Sheet, scent profile, allergen disclosure, shelf-life and storage notes, compatible & incompatible pairings, and alternatives chemicals.
	Everything will be cited.
	Connections: This is an intermediate tool that is used to research a chemical for formulation and exploring the use of a new chemical.  This may be the first stop for an advanced user of the second step in the chain for a novice perfumer to gather more information about a particular chemical.
	Link: https://chatgpt.com/g/g-68cf0fdda0e08191989d65469b6d5583-chem-card-generator


Formulation Checker: checks a draft formulation against current IFRA category limits for Category 4 (Fine Fragrance) at the standard 20% fragrance concentration, flags likely allergens, and suggests adjustments.  Notes potential reactivity or stability conflicts.
	Assumptions: Performs calculation against IFRA Category 4 - Fine fragrance.  The calculator will default to 20% fragrance concentration for the formulation.
	Inputs: CSV file with the following information: Ingredient, CAS, %InConcentrate_w_w, IsNatural(yes/no), IsBlend(yes/no), Constituents_JSON
	Outputs: Disclaimer that all calculations should be verified based on specific supplier information and current IFRA limits.
Identify if formulation appears to meet regulations (ingredients under 90% threshold), approach (limits over 90%-100%), or exceed IFRA threshold (over 100%).  Alert if allergens threshold require a label warning. Identify chemical constituent parts that exceed thresholds. 
Provide mathematical alternatives to adjust the formulation when limits approach or exceed IFRA thresholds.
	
	Connections: This is an advanced tool that is used to check a chemical formulation against recommended safety limits provided by IFRA.  

Link: https://chatgpt.com/g/g-68cf267a5a688191a33852b0e28c9586-ifra-calculator
<img width="848" height="1701" alt="image" src="https://github.com/user-attachments/assets/e97dbd71-bd97-4f15-83f2-2135ca1819a8" />
