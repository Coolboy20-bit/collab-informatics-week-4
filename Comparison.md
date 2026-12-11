# Week 4: XML vs JSON comparison

Team members: Min Han Tun(6812074) , Aung Kyaw Hein (6812132) , ______________________

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

-XML: As attributes inside the opening <patient> tag, for example <patient id="P-101" status="critical">.

-JSON: As key-value pairs inside the patient object, for example "id": "P-101" and "status": "critical".

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: As repeated `<allergy>` child elements inside the patient element.
- JSON: As an array of strings, for example `"allergies": ["penicillin", "latex"]`.

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

patients.xml: 912 characters
patients.json: 1001 characters (530 characters minified)

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?
Indented JSON is designed for humans to read, while minified JSON is designed to reduce file size and network transfer overhead. A web API will usually send minified JSON

___

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON does not need special HTML escaping for the ampersand (&). We can write "Sepsis & dehydration" directly.

Inside a JSON string, quotation marks ("), backslashes (\), and control characters such as newlines and tabs must be escaped.
___

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| Student | Path | Value |
|---|---|---|
| Min Han Tun | `clinic.patients[0].contact.phone` | `"555-0142"` |
| Aung Kyaw Hein | `clinic.patients[1].contact.preferredLanguage` | `"English"` |


## 6. Which format would you choose?

We would choose JSON for modern web applications and APIs because it is lightweight, easy to read and works naturally with JavaScript. We would still choose XML when working with systems that require structured markup or existing XML-based applications.
___
