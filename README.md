# EPA 608 practice questions (free, with explanations)

**Printable version:** [EPA608-Free-Sample-20-Questions.pdf](EPA608-Free-Sample-20-Questions.pdf) (the same 20 questions with an answer key and citations).

20 original practice questions for the EPA Section 608 refrigerant technician certification exam, 5 each from Core, Type I, Type II and Type III, each with the correct answer, a short explanation and the source it is based on (most cite a section of 40 CFR Part 82). The same questions run as an interactive quiz at **[sentry-epa608.judestrahm.workers.dev](https://sentry-epa608.judestrahm.workers.dev/)**.

- `questions.json`: the 20 questions as JSON (`area`, `question`, `choices`, `answer`, `explanation`, `ref`)
- Leak rate rules with worked examples: [https://sentry-epa608.judestrahm.workers.dev/leak-repair/](https://sentry-epa608.judestrahm.workers.dev/leak-repair/)
- Test format and next steps: [https://sentry-epa608.judestrahm.workers.dev/test-faq/](https://sentry-epa608.judestrahm.workers.dev/test-faq/)
- Numbers to memorize: [https://sentry-epa608.judestrahm.workers.dev/cheat-sheet/](https://sentry-epa608.judestrahm.workers.dev/cheat-sheet/)

Independent study aid. Not affiliated with or endorsed by the U.S. EPA or any certifying organization. These are original questions, not actual test items. Rules change: check the current regulations on [eCFR](https://www.ecfr.gov/current/title-40/chapter-I/subchapter-C/part-82/subpart-F) before your test.

<!-- look:start -->
## Look inside the full practice bank

The full bank is one 27-page PDF: 100 original questions (25 each for Core, Type I, Type II and Type III), each area followed by an answer key that explains every answer and cites its source (92 of the 100 cite a 40 CFR Part 82 section), plus a one-page sheet of the numbers to memorize. Three real pages:

| Page 16: Type II questions | Page 19: answer key with citations | Page 27: numbers to memorize |
|---|---|---|
| ![Page 16 of the PDF](look/type2-questions.jpg) | ![Page 19 of the PDF](look/type2-answers.jpg) | ![Page 27 of the PDF](look/numbers.jpg) |

| Section | Questions | Pages |
|---|---|---|
| How to use it | | 2 |
| Core | 25 | 3 to 8 |
| Type I (small appliances) | 25 | 9 to 14 |
| Type II (high-pressure) | 25 | 15 to 20 |
| Type III (low-pressure) | 25 | 21 to 26 |
| Numbers to memorize | | 27 |

Price: $15 one-time. Checkout opens soon on [sentry-epa608.judestrahm.workers.dev](https://sentry-epa608.judestrahm.workers.dev/#get); the 20 free questions and the study guides are live now.

**Want an email when checkout opens?** Click **Watch** at the top of this repo, choose **Custom**, tick **Releases**, then **Apply**. A release named "Checkout open" is published here the day the full bank goes on sale, and GitHub emails everyone watching releases. Nothing else is sent.
<!-- look:end -->

<!-- study-guides:start -->
## Study guides on the site

Free topic guides with worked examples, all at [sentry-epa608.judestrahm.workers.dev](https://sentry-epa608.judestrahm.workers.dev/):

- [EPA 608 core practice questions (free, with answers)](https://sentry-epa608.judestrahm.workers.dev/core/)
- [EPA 608 Type I practice questions (free, with answers)](https://sentry-epa608.judestrahm.workers.dev/type-1/)
- [EPA 608 Type II practice questions (free, with answers)](https://sentry-epa608.judestrahm.workers.dev/type-2/)
- [EPA 608 Type III practice questions (free, with answers)](https://sentry-epa608.judestrahm.workers.dev/type-3/)
- [EPA 608 cheat sheet: evacuation levels and numbers to memorize](https://sentry-epa608.judestrahm.workers.dev/cheat-sheet/)
- [EPA 608 test FAQ: questions, passing score, Universal and your card](https://sentry-epa608.judestrahm.workers.dev/test-faq/)
- [EPA 608 leak rate rules: thresholds, calculation and repair timelines (2026)](https://sentry-epa608.judestrahm.workers.dev/leak-repair/)
<!-- study-guides:end -->

## Questions

**1. What is the Montreal Protocol?** _(Core)_

- A. A U.S. law that sets technician pay rates
- B. A shipping rule for refrigerant cylinders
- C. An international treaty that phases out the production and use of ozone-depleting substances
- D. An equipment-testing standard for recovery machines

<details><summary>Answer</summary>

**C.** The Montreal Protocol is the international agreement to phase out ozone-depleting substances. Title VI of the U.S. Clean Air Act carries out those commitments, including Section 608 for refrigerant management. Source: Clean Air Act Title VI (42 U.S.C. 7671 et seq.).

</details>

**2. Which description fits recycling refrigerant?** _(Core)_

- A. Reprocessing refrigerant to the purity specification in Appendix A and verifying it by laboratory analysis
- B. Removing refrigerant and storing it unchanged
- C. Destroying refrigerant in an approved incinerator
- D. Cleaning recovered refrigerant for reuse, such as by oil separation and filter-driers, without meeting full reclamation requirements

<details><summary>Answer</summary>

**D.** Recycling cleans refrigerant for reuse in equipment of the same owner, typically with oil separation and filter-driers. It does not have to meet the full reclamation standard. Source: 40 CFR 82.152 (definition of recycle).

</details>

**3. Which certification covers all appliance categories handled under Type I, Type II and Type III?** _(Core)_

- A. Universal
- B. Type I
- C. Type II
- D. Type III

<details><summary>Answer</summary>

**A.** Universal certification covers the appliances in Types I, II and III. Source: 40 CFR 82.161.

</details>

**4. An apprentice may work on refrigerant systems without certification only if:** _(Core)_

- A. The apprentice has worked for 90 days
- B. A certified technician closely and continually supervises the work
- C. The system holds under 5 pounds
- D. The owner signs a waiver

<details><summary>Answer</summary>

**B.** Apprentices are exempt from certification when a certified technician closely and continually supervises work that could release refrigerant. Both are responsible for compliance. Source: 40 CFR 82.161.

</details>

**5. Recovery cylinders should not be filled beyond about what percentage of their capacity, to leave room for liquid expansion?** _(Core)_

- A. 80 percent
- B. 100 percent
- C. 95 percent
- D. 60 percent

<details><summary>Answer</summary>

**A.** Liquid refrigerant expands when warmed, so a cylinder must never be filled liquid full. The common working limit is 80 percent of capacity, consistent with DOT outage rules. Source: Common cylinder safe-handling practice (cylinder manufacturer guidance).

</details>

**6. Which of these is listed as an example of a small appliance?** _(Type I)_

- A. A household refrigerator
- B. A 400-ton chiller
- C. A rooftop unit charged on site
- D. A split system with field-run lines

<details><summary>Answer</summary>

**A.** The definition's examples include refrigerators, freezers, room air conditioners, dehumidifiers, vending machines and drinking water coolers. Source: 40 CFR 82.152 (definition of small appliance).

</details>

**7. Do you need certification to dispose of a small appliance, such as a window air conditioner, without servicing it?** _(Type I)_

- A. Yes, Type III
- B. Yes, but only in some states
- C. No, and refrigerant may be vented first
- D. No, but the refrigerant must be recovered correctly before disposal and the final processor must verify it

<details><summary>Answer</summary>

**D.** Disposing of small appliances does not itself require certification, but the refrigerant must still be recovered to the required levels or verified as recovered by the final processor. Source: 40 CFR 82.161; 40 CFR 82.155.

</details>

**8. Small appliances are required to have which service feature to make refrigerant removal possible?** _(Type I)_

- A. A flare adapter
- B. A Schrader core removal tool
- C. A process stub
- D. A sight glass

<details><summary>Answer</summary>

**C.** Small appliances must be built with a process stub, and other appliances with a servicing aperture, to help refrigerant removal. Source: 40 CFR 82.154(e).

</details>

**9. Which task counts as 'opening' a small appliance?** _(Type I)_

- A. Attaching gauges to the process stub
- B. Cutting its sealed system open
- C. Reading pressures
- D. Connecting a recovery hose

<details><summary>Answer</summary>

**B.** Opening is any work that would release refrigerant to the atmosphere. Connecting gauges or hoses does not count. Source: 40 CFR 82.152 (definition of opening).

</details>

**10. What does it mean if a final processor knowingly accepts a false signed statement about refrigerant recovery?** _(Type I)_

- A. That acceptance is a violation
- B. Nothing, the paperwork protects the processor
- C. The processor is protected if the paperwork looks complete
- D. The statement is automatically corrected

<details><summary>Answer</summary>

**A.** Accepting a statement or contract that the recipient knew or had reason to know was false is a violation. Source: 40 CFR 82.155.

</details>

**11. A refrigerant has a liquid saturation pressure of 45 to 170 psia at 104 degrees F. Its appliance is classified as:** _(Type II)_

- A. High-pressure
- B. Low-pressure
- C. Medium-pressure
- D. Very high-pressure

<details><summary>Answer</summary>

**C.** Medium-pressure covers 45 to 170 psia at 104 degrees F. R-134a and R-12 are listed examples. Source: 40 CFR 82.152 (definition of medium-pressure appliance).

</details>

**12. Using new recovery equipment, what vacuum is required for a medium-pressure appliance with a full charge of 120 pounds?** _(Type II)_

- A. 10 inches of mercury vacuum
- B. 0 inches of mercury
- C. 15 inches of mercury vacuum
- D. 4 inches of mercury vacuum

<details><summary>Answer</summary>

**A.** Medium-pressure appliances with a full charge under 200 pounds need 10 inches Hg vacuum. Source: 40 CFR 82.156(a), Table 1.

</details>

**13. Which of these is considered 'major' maintenance, service or repair under the definitions?** _(Type II)_

- A. Removing a compressor
- B. Replacing a filter-drier cap
- C. Checking pressures with gauges
- D. Cleaning a condenser coil without opening the circuit

<details><summary>Answer</summary>

**A.** Major work includes removing a compressor, condenser, evaporator or auxiliary heat exchange coil, or leaving an opening over 4 square inches of flow area open for over 15 minutes. Source: 40 CFR 82.152 (definition of major maintenance, service or repair).

</details>

**14. A high-pressure appliance needs a repair that is not major, and it will not be evacuated to the atmosphere afterward. Before it is opened, it must be evacuated to:** _(Type II)_

- A. A pressure no higher than 0 psig
- B. At least 15 inches of mercury vacuum
- C. 25 mm Hg absolute
- D. At least 10 psig

<details><summary>Answer</summary>

**A.** For non-major repairs not followed by evacuation to the atmosphere, medium-, high- and very high-pressure appliances must be evacuated to no higher than 0 psig before opening. Source: 40 CFR 82.156(a)(1).

</details>

**15. Which action is a violation of the venting prohibition?** _(Type II)_

- A. Releasing nitrogen after a pressure test
- B. Releasing water from a condensate pan
- C. Minimal loss when disconnecting gauges while following required practices
- D. Knowingly releasing recovered R-22 from a cylinder into the air

<details><summary>Answer</summary>

**D.** Knowingly releasing recovered class I or II refrigerant (such as R-22) violates the rule. Nitrogen is exempt, and minimal releases in good-faith recovery are not violations. Source: 40 CFR 82.154(a)(1)-(3).

</details>

**16. Which refrigerant is listed as a low-pressure example?** _(Type III)_

- A. R-22
- B. R-123
- C. R-410A
- D. R-134a

<details><summary>Answer</summary>

**B.** R-11, R-123, R-113 and R-245fa are listed examples of low-pressure refrigerants. Source: 40 CFR 82.152.

</details>

**17. When pressurizing a low-pressure appliance whose refrigerant boils at or below 85 degrees F at standard atmospheric pressure, which method must not be used?** _(Type III)_

- A. Methods such as nitrogen that require later purging
- B. Controlled hot water
- C. Heating blankets
- D. The system's own refrigerant vapor

<details><summary>Answer</summary>

**A.** For low-pressure refrigerants boiling at or below 85 degrees F at 29.9 inches Hg, the rule bars pressurizing methods such as nitrogen that require subsequent purging. Source: 40 CFR 82.156(a)(1)(ii).

</details>

**18. Why must care be taken to keep water from freezing in the tubes while evacuating a low-pressure chiller?** _(Type III)_

- A. Freezing water can split the tubes and cause leaks
- B. Ice raises the pressure
- C. It improves recovery rate
- D. It damages the cylinder

<details><summary>Answer</summary>

**A.** Evacuating a chiller with water in the tubes can cool them below freezing, rupturing tubes and mixing water with refrigerant. Keep water flowing or drained. Source: EPA Section 608 technician training topics, low-pressure equipment.

</details>

**19. Does disposing of a low-pressure appliance require certification?** _(Type III)_

- A. No
- B. Only for appliances over 1,000 pounds
- C. Only Type I
- D. Yes, Type III or Universal

<details><summary>Answer</summary>

**D.** Type III certification covers disposing of low-pressure appliances. Disposal-only exceptions cover only small appliances, MVACs and MVAC-like appliances. Source: 40 CFR 82.161.

</details>

**20. A Type III exam must contain at least how many Type III questions?** _(Type III)_

- A. 10
- B. 25
- C. 50
- D. 100

<details><summary>Answer</summary>

**B.** Each exam must have at least 25 core questions plus at least 25 questions from each relevant technician group. Source: 40 CFR 82.161.

</details>

## License

Questions and explanations: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit with a link to the source site above.
