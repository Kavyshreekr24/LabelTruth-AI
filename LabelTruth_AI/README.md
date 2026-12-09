# LabelTruth AI — Packaged Food Ingredient & Additive Detective

A responsive, offline-first educational web app that reviews packaged-food ingredient lists. It is built with plain HTML, CSS and JavaScript.

## Run it

1. Create a folder named `LabelTruth_AI`.
2. Save `index.html` and `README.md` in that folder.
3. Open `index.html` in a browser, or open the folder in VS Code and use the Live Server extension.
4. Select one of the four sample foods, or paste an ingredient list and click **Analyze ingredients**.

No npm, build step, backend server, API key or external library is required.

## Features

- Ingredient text analysis with recognizable sugar names and common INS additive codes.
- Helpful ingredient signals such as whole grains, nuts/seeds, vegetables and fortification.
- Oil, refined flour, salt/sodium and additive watch-outs.
- Keyword-based potential allergen flags.
- Educational notes for diabetes/blood glucose, blood pressure and heart-health considerations.
- A rough processing-marker indicator (not an official NOVA classification).
- Practical swap ideas, four sample labels, print-friendly report.
- Local image preview and browser-camera capture.

## Important limitations

- **No OCR:** image upload and camera capture preview the photo but do not extract text. Type or paste the ingredient list for analysis. Reliable OCR requires an OCR engine or service, which is intentionally excluded to keep this project to two files with zero external dependencies.
- **Not a connected generative AI model:** the analysis is a transparent, rule-based JavaScript engine. It detects known keywords and patterns; it does not understand every ingredient, calculate exact additive exposure, or verify manufacturer claims.
- **No nutrient calculations:** ingredient lists generally do not provide exact quantities. Check the package nutrition panel for serving size, energy, carbohydrates, total/added sugars, fibre, sodium, saturated fat and trans fat.
- **Allergen detection is keyword-based:** always read the package's allergen declaration and cross-contact warning. Manufacturers may use alternate names or shared equipment.
- **Condition notes are general education:** this app cannot prescribe a diet or determine whether a food is safe for an individual. People with diabetes, hypertension, food allergies, kidney disease or other conditions should follow personalized advice from a qualified clinician or dietitian.
- **Camera access:** browsers generally require permission and a secure context (localhost/Live Server or HTTPS). File upload works when opened directly.

## Suggested project explanation

LabelTruth AI helps consumers understand packaged-food labels beyond front-of-pack marketing. Users can enter an ingredient list or choose a sample product. A client-side analysis engine identifies common added-sugar names, selected INS additive codes, oils, refined ingredients and potential allergens. It then presents a structured report with condition-aware educational cautions, processing clues and practical alternatives. The project emphasizes explainable rules, privacy-friendly local processing and responsible health communication.

## Customization

Open `index.html` and edit the `samples` object to add products. Extend `sugarTerms`, `additives`, `processingSignals` and the allergen rules to recognize more label terms. Keep all health statements cautious and evidence-aware.
