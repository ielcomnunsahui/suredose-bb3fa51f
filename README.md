# SureDose

Build a clean, production-ready web application called “SureDose”.

OVERVIEW

SureDose is a treatment guidance and adherence platform that helps patients take their medication correctly and completely through guided interaction, reminders, adaptive responses, and safe escalation logic.

SureDose is designed to support multiple diseases and treatment types over time.

For the current MVP and prototype, use malaria treatment as the primary and active use case.

This should be a functional web app prototype, not just a landing page.

The app must support THREE main user flows:

1. Patient self-start flow

2. Pharmacist-assisted activation flow

3. Doctor-assisted activation flow

PRIMARY PRODUCT GOAL

SureDose should feel like a guided treatment completion system, not a generic reminder app.

POSITIONING

- SureDose is not malaria-only

- SureDose is a broader medication adherence and treatment support platform

- Malaria is the first use case for rollout and MVP testing

- The product should be structured in a way that can later expand to other diseases and treatments without redesigning the core system

DESIGN REQUIREMENTS

- Clean healthcare UI

- White background with green accents

- Mobile-first design

- Large buttons

- Simple, highly readable interface

- Minimal typing

- Clear step-by-step navigation

- Rounded cards, progress bars, and clear visual hierarchy

- Smooth transitions between steps

- Designed primarily for mobile users in Nigeria

HOMEPAGE

Create a homepage with a short hero section and 4 main action buttons.

Hero text:

Title: SureDose

Subtitle: Helping patients complete treatment correctly and completely

Supporting line: Treatment doesn’t fail only at the point of prescription. It often fails at home.

Buttons:

1. Start with your code

2. Pharmacist activation

3. Doctor activation

4. Learn about SureDose

Also include a simple info section below explaining:

- SureDose guides patients dose by dose

- It supports both coded and non-coded drug packs

- It works through low-friction guided treatment flows

- It is starting with malaria treatment

- It is designed to expand to other diseases over time

===================================

CURRENT MVP SCOPE

===================================

For this version of the prototype:

- Use malaria as the active disease flow

- Use malaria drugs and malaria dosing examples throughout the prototype

- Keep the product architecture generic enough to later support other disease categories such as antibiotics, tuberculosis, hypertension, diabetes, maternal care, and other long-course treatments

This means:

- UI labels should not overly hardcode the entire product as malaria-only

- Disease-specific logic in this prototype should be malaria-specific

- Product structure should remain extensible

===================================

PATIENT FLOW

===================================

Context:

This flow is for a patient who already has a SureDose code from a drug pack, pharmacist, or doctor.

PATIENT STEP 1 — CODE ENTRY

Create a screen with:

- Heading: Start your treatment

- Subtext: Enter your treatment code to begin guided treatment

- Input field: Enter your treatment code

- Primary button: Continue

PATIENT STEP 2 — CODE VALIDATION

After the code is entered:

- Validate the code

- Display treatment summary from mock data:

  - Disease: Malaria

  - Drug name

  - Drug strength

  - Treatment duration

  - Number of doses

- Show status badge: Code verified

- Button: Continue

PATIENT STEP 3 — WELCOME SCREEN

Display:

- Heading: You’re set up for guided treatment

- Message: We will guide you dose by dose until your treatment is complete

- Show:

  - Condition being treated

  - Total doses

  - Duration

  - Starting status

- Button: Set up treatment

PATIENT STEP 4 — LANGUAGE SELECTION

Let patient choose preferred language:

- English

- Pidgin

- Yoruba

- Hausa

- Igbo

UI should be tap-based cards, not dropdowns.

PATIENT STEP 5 — REMINDER MODE

Let patient choose how they want guidance:

- SMS

- WhatsApp

- Voice calls

- Alarm-style reminders

Allow selecting one primary method.

PATIENT STEP 6 — FIRST DOSE SETUP

Ask:

- Have you already taken your first dose?

Options:

- Yes, I already took it

- No, I am starting now

- No, I want to schedule my start time

If “Yes”:

- Let user choose or input time taken

If “Starting now”:

- Set current time as first dose time

If “Schedule”:

- Let user choose a start time

PATIENT STEP 7 — SCHEDULE CONFIRMATION

System should generate a mock treatment schedule and display:

- Dose number

- Dose timing

- Duration

- End date

- Next dose time

Show summary card:

- Condition: Malaria

- Drug name

- Dose per intake

- Frequency

- Total doses

- First dose time

- Next dose time

Button:

- Confirm schedule

PATIENT STEP 8 — TREATMENT DASHBOARD

This is the core patient dashboard.

Display:

- Condition being treated

- Drug name

- Treatment status

- Current dose number, e.g. Dose 2 of 6

- Next dose time

- Total doses remaining

- Progress bar

- Current reminder mode

- Language selected

Add 3 main buttons:

- I have taken this dose

- I missed this dose

- I need help

Also add a smaller section:

- Treatment tips

- Stay hydrated

- Complete all doses even if you feel better

PATIENT STEP 9 — DOSE CONFIRMATION FLOW

When patient clicks “I have taken this dose”:

- Mark current dose as completed

- Update progress bar

- Show confirmation message:

  - Dose recorded successfully

  - Your next dose is at [time]

- Update dashboard state

PATIENT STEP 10 — MISSED DOSE FLOW

When patient clicks “I missed this dose”:

Show branching screen:

- Did you take it late?

- Did you completely skip it?

Options:

- I took it late

- I skipped it

- I’m not sure

Then show safe mock guidance and adjust schedule state.

Display:

- Updated next dose time

- Missed dose warning banner if applicable

PATIENT STEP 11 — HELP FLOW

When patient clicks “I need help”:

Show simple issue cards:

- I forgot what to take

- I vomited after taking it

- I have side effects

- I still feel sick

- I need to speak to a pharmacist or doctor

Each option should open a guided response card with safe, non-diagnostic support text and escalation suggestion where needed.

PATIENT STEP 12 — COMPLETION FLOW

After final dose is marked complete:

Show a completion screen with:

- Heading: Treatment completed

- Message: You have completed your treatment

- Post-care advice:

  - Monitor your symptoms

  - If you still feel unwell, visit a hospital or pharmacist

  - Do not stop treatment early in future

Add optional feedback:

- Are you feeling better?

  - Yes

  - No

  - Not sure

===================================

PHARMACIST FLOW

===================================

Context:

This flow is for chemists and PPMVs.

It should be fast, simple, and low-friction.

Goal: activation in under 60 seconds.

For the MVP:

- use malaria treatment as the active protocol

- structure the UI so other treatment categories can be added later

PHARMACIST STEP 1 — LOGIN

Create login screen with:

- Phone number field

- OTP field or OTP trigger

- Button: Continue

PHARMACIST STEP 2 — SELECT CONDITION AND DRUG

Display:

- Condition: Malaria (preselected for MVP)

- Drug name

- Strength

- Pack size

Use fast tap-based selection where possible.

PHARMACIST STEP 3 — CODE HANDLING

Offer two options:

1. Enter existing code

2. Generate new SureDose code

If “Enter existing code”:

- Show input/scan field

If “Generate new code”:

- Generate a mock unique treatment code

- Also generate a mock QR display card

PHARMACIST STEP 4 — BASIC PATIENT INFO

Fields:

- Patient type:

  - Adult

  - Child

- Age (optional)

- Weight (optional)

Keep input minimal.

PHARMACIST STEP 5 — DOSAGE SETUP

System should suggest a standard malaria ACT dosing plan based on mock treatment protocol.

Display:

- Recommended dose per intake

- Recommended frequency

- Recommended duration

Allow pharmacist to:

- Confirm suggested dose

- Slightly adjust dose

- Slightly adjust timing

Add safety warning if entered dose is outside safe mock range.

PHARMACIST STEP 6 — FIRST DOSE TIMING

Options:

- First dose already taken

- Start now

- Schedule later

If taken:

- capture time

PHARMACIST STEP 7 — PATIENT CONTACT

Fields:

- Phone number

- Optional WhatsApp number

PHARMACIST STEP 8 — REVIEW AND ACTIVATE

Display review summary:

- Condition

- Drug

- Strength

- Patient type

- Dose

- Frequency

- Duration

- First dose status

- Contact number

- Generated or entered code

Button:

- Activate Treatment

After activation:

- Show success state

- Generate code if needed

- Simulate sending SMS or onboarding message

- Allow transition into patient continuation setup

===================================

DOCTOR FLOW

===================================

Context:

This flow is for clinical or hospital use.

It should be more detailed, more accurate, and clinically aligned.

It should support standard treatment and more customized treatment logic.

For the MVP:

- use malaria as the active disease

- design the structure so other disease protocols can be added later

DOCTOR STEP 1 — LOGIN

Create login screen with:

- Doctor ID or phone number

- OTP or code verification

- Button: Continue

DOCTOR STEP 2 — PATIENT PROFILE

Collect:

- Age

- Weight

- Sex

- Pregnancy status if applicable

- Severity:

  - Uncomplicated malaria

  - Severe malaria

Make this screen structured and easy to complete.

DOCTOR STEP 3 — DIAGNOSIS / PRESCRIPTION TYPE

Options:

- Standard malaria treatment (ACT)

- Custom prescription

DOCTOR STEP 4 — DRUG SELECTION

Fields:

- Condition: Malaria

- Drug name

- Strength

- Form

  - Tablet

  - Suspension

  - IV

DOCTOR STEP 5 — DOSAGE ENGINE

Use a mock clinical dosing engine.

System should calculate a recommended dose based on:

- Age

- Weight

- Severity

- Treatment type

Display recommendation:

- Dose per intake

- Frequency

- Duration

- Total number of doses

Doctor can:

- Accept recommendation

- Adjust manually

If manual entry goes outside safe mock range:

- Show prominent warning

- Require reconfirmation

DOCTOR STEP 6 — TREATMENT PLAN CONFIRMATION

Display a clean summary:

- Condition being treated

- Drug selected

- Route/form

- Dose per intake

- Frequency

- Duration

- Total doses

- Patient category

- Severity

Button:

- Confirm treatment plan

DOCTOR STEP 7 — FIRST DOSE STATUS

Options:

- Administered in clinic

- To be taken at home

- Scheduled to start later

If administered in clinic:

- Record first dose as completed

DOCTOR STEP 8 — PATIENT CONTACT

Fields:

- Patient phone number

- Optional caregiver number

DOCTOR STEP 9 — ACTIVATE SUREDOSE GUIDANCE

After confirmation:

- Generate treatment code or direct onboarding link

- Simulate sending onboarding message

- Show success state:

  - Guidance activated

  - Patient can continue setup on their device

===================================

PATIENT CONTINUATION AFTER PHARMACIST OR DOCTOR ACTIVATION

===================================

After pharmacist or doctor activation, patient continues into a simplified onboarding flow:

- Language selection

- Reminder mode selection

- Schedule confirmation

- Treatment dashboard

- Dose tracking

- Help flow

- Completion flow

===================================

LEARN ABOUT SUREDOSE PAGE / SECTION

===================================

Create a simple informational page or modal with:

- What SureDose does

- Why treatment often fails at home

- Why the MVP starts with malaria

- How SureDose helps patients complete doses

- Why pharmacist and doctor activation matters

- Why local-language and low-literacy support matter

- How the platform can expand to other treatments over time

Include two CTA buttons:

- Start treatment

- Partner with us

===================================

KEY DIFFERENCE BETWEEN FLOWS

===================================

Pharmacist flow:

- Fast

- Minimal input

- Retail setting

- Based on standard malaria dosing in the MVP

Doctor flow:

- More detailed

- Weight-based logic

- Clinical validation

- Can handle more complex malaria treatment setup in the MVP

Patient flow:

- Guided continuation

- Minimal cognitive load

- Progress-based treatment support

===================================

BACKEND / APP LOGIC

===================================

Use mock backend logic and state management to simulate:

1. Treatment scheduling engine

- Create full treatment schedule

- Track next dose

- Track completed doses

- Track remaining doses

2. Weight-based dosing logic for doctor flow

- Use mock calculation logic

- Display recommended treatment plan

3. Dose validation system

- Show warnings for out-of-range dosing

- Prevent obviously unsafe inputs

4. Missed dose adjustment logic

- Adjust timing after late dose or skipped dose

- Reflect this in dashboard

5. Progress tracking

- Progress bar

- Dose count

- Completed treatment state

6. Activation logic

- Existing code path

- Generated code path

- Transition patient into dashboard setup

7. Extensible treatment architecture

- Structure mock data models so “condition” is a field

- Allow future support for diseases beyond malaria

- Keep core scheduling and adherence logic reusable across conditions

===================================

IMPORTANT PRODUCT RULES

===================================

- Must feel like a guided treatment system, not a reminder tool

- Must support low literacy users

- Must minimize input steps

- Must prevent unsafe dosage

- Must work for both coded and non-coded drug packs

- Must keep UX simple and reassuring

- Must be mobile-first

- Must use mock data but realistic logic

- Must show clear success, warning, and help states

- Must make the patient always feel supported through treatment

- Must reflect that malaria is the current MVP, not the entire long-term platform

===================================

FINAL OUTPUT

===================================

Create a fully interactive clickable prototype with:

- Homepage

- Patient self-start flow

- Pharmacist activation flow

- Doctor activation flow

- Learn about SureDose page/section

- Working treatment dashboard

- Dose tracking interactions

- Missed dose flow

- Help flow

- Completion flow

Use realistic mock data and polished healthcare product styling.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/a84ea911-75d4-4b52-a96b-2455fb633647).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
