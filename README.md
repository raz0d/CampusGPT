# CampusGPT

**An offline Android study assistant for students, built by Razod™.**

CampusGPT lets you ask questions about your coursework, trace a C program, or scan a printed maths problem and work through the solution. It runs a language model on your phone and searches a local collection of course notes, lecture slides, and practice material. Once you have the app, model, and course archive set up, you can study in Airplane Mode.

> [!WARNING]
> **CampusGPT is still in active development.** The custom RAG training and retrieval system has known vulnerabilities. Fixes are a priority and will roll out in upcoming updates as they are tested. For now, use trusted, non-sensitive study materials only. Keep private student records, credentials, and confidential documents out of the app.

## What can I ask?

| Subject | Try asking |
| --- | --- |
| Mathematics | “Find the Maclaurin expansion of e^x up to the fourth degree. Show how each coefficient is calculated.” |
| Programming for Problem Solving | “What does this C program print? Trace how the pointer changes the value.” Include the code with your question. |
| Basics of Electrical and Digital Electronics | “Explain Kirchhoff’s current law using a junction with two incoming currents and one outgoing current.” |
| Fundamentals of Cyber Security | “What is phishing? Give me an example and explain the warning signs.” |

Choose the relevant subject before asking. For course-specific questions, include the topic or unit so CampusGPT can narrow the search.

## Getting started on Android

The development build targets **ARM64 Android phones**. The primary test device is a POCO X4 Pro with a Snapdragon 695, 6 GB of RAM, and Android 13. These are reference specifications, not established minimum requirements.

### What you need

Setup requires three separate files. An APK alone does not contain the full study assistant.

| File | Purpose |
| --- | --- |
| `app-debug.apk` | Android app, native inference engine, maths solver, and bundled OCR model |
| `CampusGPT_knowledge_base.zip` | Course material that CampusGPT indexes on the phone |
| Qwen2.5-1.5B-Instruct in `Q4_K_M` GGUF format | Language model used to generate explanations locally |

The Math Scanner debug APK is about **29.9 MiB**. The separate model is roughly **1 GB**. Leave additional space for the course archive and its searchable database.

### First run

1. Copy the three files to your phone. Keep the knowledge archive zipped.
2. Install the APK from a trusted build and open **CampusGPT**.
3. Tap **Import / update knowledge**, choose `CampusGPT_knowledge_base.zip`, and wait for indexing to finish.
4. Select the separate Qwen GGUF file and load the model.
5. Choose **Fundamentals of Cyber Security**, turn on Airplane Mode, and ask **“What is phishing?”**
6. Check the answer and its references against your course materials. Use **Stop** to interrupt generation or **Unload** to free model memory.

If you use Android Debug Bridge, run `adb install -r app-debug.apk` from the folder containing the APK. An in-place update requires a compatible signing certificate.

**Upgrading from an older build?** If you missed the answer-reference update, reimport the same ZIP once to refresh the stored references. The Math Scanner update alone does not require another import.

## How CampusGPT answers questions

### Course questions

CampusGPT uses **retrieval-augmented generation (RAG)**. The custom training workflow prepares course material for search. Importing a new archive updates the local index without retraining Qwen’s model weights.

1. **Index the material.** CampusGPT builds a searchable SQLite FTS4 database from note sections, lecture slides, and practice answers.
2. **Find relevant passages.** The search uses subject filters, skips generic request words, and recognizes variations in maths terminology. A match in the topic title ranks above a passing mention in the body.
3. **Choose context.** Up to three relevant results go into the prompt. Several results can come from the same source type when those are the best matches.
4. **Explain the answer.** Qwen runs locally through llama.cpp and an Android JNI bridge. The app ranks references by topic relevance so you can check the explanation against the material.

The development archive contained **3,695 indexed records** across four subjects.

| Material | Records |
| --- | ---: |
| Note sections | 140 |
| Lecture slides | 1,445 |
| Practice answers linked to questions | 2,110 |
| **Total** | **3,695** |

Some practice questions share the same supporting text. The count represents searchable records, not 2,110 independently written solutions.

### C program output

When you ask what a C program prints, CampusGPT skips course retrieval and asks Qwen to trace the supplied code. It requests the output first, followed by a short explanation. If you leave out the code, the app can ask for it or reuse a snippet from the preceding turn.

Try asking what this program prints and why.

```c
#include <stdio.h>

int main(void) {
    int x = 4;
    int *p = &x;
    *p += 3;
    printf("%d", x);
    return 0;
}
```

The expected output is `7` because `p` points to `x`. The model explains the code by reasoning through it. Use a compiler to verify the result.

### Printed Math Scanner

1. Open **MATH SCANNER** and take a photo or select one from the gallery.
2. Rotate and crop the preview to isolate one printed question.
3. Review the editable text produced by the bundled ML Kit recognizer. Correct the notation before solving.
4. Submit the corrected question. A Kotlin solver handles supported calculations, and CampusGPT searches only the Mathematics material for relevant context.
5. Qwen uses the solver result and retrieved material to explain the steps.

The solver covers selected forms of arithmetic, polynomial differentiation and integration, partial derivatives, determinants, linear systems, polynomial limits, and Maclaurin expansion. It flags unsupported forms. Coverage varies by expression.

> [!TIP]
> Check exponents, roots, signs, and fraction bars carefully. If the scanner reads `x²` as `x2`, correct it to `x^2`. For a stacked fraction, use parentheses such as `(x+1)/(x-1)` to preserve the grouping.

## Technical overview

| Component | Implementation |
| --- | --- |
| Android application | Kotlin and Java, package `edu.campusgpt.offline` |
| Native inference | llama.cpp through JNI, targeting `arm64-v8a` |
| Language model | Qwen2.5-1.5B-Instruct, Q4_K_M quantization |
| Course search | SQLite FTS4 with subject filtering and topic ranking |
| Printed text recognition | Bundled ML Kit Latin text recognition |
| Maths calculations | Kotlin solver with explicit handling of unsupported expressions |

The reported Math Scanner APK requests no internet, network-state, camera, or storage permissions. The OCR model ships inside the APK, so recognition does not require a model download on first use.

## Testing and limitations

The following results come from development builds. They describe individual checks, not a guarantee of answer accuracy.

| Check | Reported result |
| --- | --- |
| Android build | Debug APK assembled, unit tests ran, and Android test code compiled |
| Solver regression tests | 9 passed, including an unsupported integral |
| Retrieval checks | 6 passed against the four-subject archive |
| OCR smoke test | 1 passed on an API 37 x86_64 emulator using a generated printed question |
| Physical phone | Earlier offline generation worked on the POCO X4 Pro. The full scanner workflow still needs validation on that phone. |

Real camera images, memory use with OCR and Qwen running together, and end-to-end scanner performance in Airplane Mode still need testing. Handwriting and complex equation layouts may produce unreliable results. A relevant reference can still lead to an incorrect explanation, so check important answers against the original material.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No course results | Confirm the ZIP finished importing, check the selected subject, and retry with a specific topic such as “logic gates.” |
| References point to the wrong section | Reimport the archive if upgrading from a build that predates the reference-ranking fix. |
| The app opens but cannot generate an explanation | Check that the separate GGUF file is present and loaded. |
| The scanner solves a different expression | Crop to one question and compare the editable text with the original, especially brackets and powers. |
| Generation is slow | Try a shorter question, stop the current response, or unload the model when finished. Speed depends on the phone and prompt length. |

## What’s next

**Many more features are coming soon.** The immediate priorities are to fix vulnerabilities in the custom RAG system, improve source selection, and test the complete scanner workflow on physical devices. Further work will focus on equation recognition, broader solver coverage, and memory use on mid-range phones.

## Feedback and security reports

For an ordinary bug, include the app build, phone model, Android version, selected subject, a non-sensitive example, and the expected and actual results. For a retrieval issue, mention which course section should have been used.

Please report security vulnerabilities privately to the maintainer. Keep exploit details, private course materials, and personal data out of public issues.
