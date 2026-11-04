# README – LabBridge (Hackathon 3 redo)

## What it does

LabBridge helps you understand your blood test results. You paste your results as text, upload a file (a photo, PDF, TXT or CSV of your lab report), or pick one of the example reports. The app sends it to the Gemini API and gets back an explanation in simple English. You get:

- a short summary of your results
- a table with each value, the normal range and if it's normal or needs attention
- a bar for each value that needs attention, so you can see how far it is from the normal range
- a short script for calling the GP practice, in Dutch and English
- information about costs and insurance for students
- advice on where to go: huisarts, HAP or 112

## Who it is for

International students in the Netherlands who get a blood test but don't understand the results. Many of them don't speak Dutch, aren't registered with a huisarts yet, and don't know how the Dutch health system or insurance works.

It is not for doctors, and it doesn't diagnose anything. It also doesn't replace a doctor. It helps you prepare for the visit.

## Which SDG and why

SDG 10 – Reduced Inequalities. Dutch patients can ask their own GP or read Dutch websites. International students often can't, because of the language, because they have no GP yet, or because they don't know what a visit costs. That means they get less out of the same healthcare system. LabBridge tries to give them the same starting point.

## How the AI is used

1. The user gives the lab results (text, file or example).
2. Our code first checks that it really is a lab report. If you type something that isn't medical, the app tells you and doesn't send it to the AI.
3. Our code also checks for life-threatening values, like very high potassium. If it finds one, it shows a 112 warning at the top before the AI is even asked.
4. Our code sends the results to the Gemini API (model: Gemini 3.5 Flash Lite) with instructions: explain in simple language, don't give a diagnosis, always point to a doctor.
5. Gemini sends back the explanation.
6. The app shows it in sections (summary, table, bars, phone script, costs, triage).

Without the API the app can't explain your own report. Only for the example reports there is a saved backup answer, in case the API doesn't work.

## How to run it

1. You need Python 3.10 or newer. No extra libraries are needed.
2. Make a file called `.env` in the main folder with:
   ```
   GEMINI_API_KEY=your_key_here
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```
3. Start the app:
   ```
   python3 src/app.py
   ```
4. Open http://localhost:8080 in your browser.
5. To run the tests:
   ```
   python3 test_guardrails.py -v
   ```

## Demo

https://youtu.be/gy9omRDuFRA

In the video we show two example reports: one with a dangerous potassium value (the app shows the 112 warning first) and one with low Vitamin D (a normal case with tips for the GP visit).

## Ethical reflection

The biggest risk of LabBridge is that it gives a wrong explanation to someone who can't check it. Our users are exactly the people who don't understand lab results, so if the AI or the app makes a mistake, they will probably believe it. We saw this in our first demo: the Vitamin D bar showed 22 nmol/L on the wrong side of the target zone, so the picture looked better than the real number. Someone could think they are fine and not go to the doctor. We fixed this, but it showed us how easy it is to mislead people. A second risk is that the tool works best in English and Dutch, so students who speak other languages get worse help, which is the opposite of what we want for SDG 10. A third risk is medical advice: our first version suggested a specific vitamin D dosage question, which is a decision for the doctor, not for an app. We changed it, so now the app tells you to ask the doctor what treatment they recommend. A fourth risk is privacy: the report text is sent to Google's Gemini API, so users should not upload a report with their name or BSN on it.

To limit this, the app always says it's for education only and points to a huisarts, the HAP or 112. If a value is life-threatening, like very high potassium, our code shows a 112 warning before the AI is even asked, so this doesn't depend on the AI. It links to Thuisarts.nl, which is checked by Dutch GPs (NHG). Next we want to test the output on more real lab reports and in more languages before anyone uses it. This matters because many students can't just ask their own GP: in 2024 about 60% of GP practices in the Netherlands stopped taking new patients, and an estimated 45,000 to 194,000 people have no GP at all (Algemene Rekenkamer, *Focus on Shortage of General Practitioners*, 2025: https://english.rekenkamer.nl/documents/2025/04/02/focus-on-shortage-of-general-practitioners).
