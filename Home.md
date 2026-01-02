No need documentaion, just facts and stories about APIs.

# Quick Start

Rentgen is designed to make API testing simple: import one valid request, let the tool understand your API structure, generate tests automatically, and run them instantly.

Follow these steps:

---

## 1. Import a cURL request
Copy any valid cURL request (the one you would normally run in Postman or terminal) and paste it into Rentgen.

Rentgen will automatically convert it into a request inside the tool.

---

## 2. Send the request
Click **Send**.

If the response returns **2xx**, Rentgen treats it as your **baseline “correct” request**.

---

## 3. Automatic field mapping
Rentgen will try to map all fields in the request and response automatically:

- Data types  
- Required / optional fields  
- Object structure  
- Arrays  
- Common constraints (length, format, etc.)

If something is mapped incorrectly, you can adjust it manually in the **Mapping** panel.

---

## 4. Generate and Run the tests
Once the mapping looks correct, click **Generate Test and Runs**.

Rentgen will create dozens of test cases automatically, including:

- Boundary tests  
- Missing field tests  
- Invalid type tests  
- Trimming tests  
- Method validation  
- Header & CORS checks  
- Security hygiene checks  
- and many more


Rentgen runs all tests **locally**, without cloud, without tracking, and without storing your data.

---

## 5. Review results
You’ll immediately see:

- Which tests passed  
- Which tests failed  
- The exact request/response used  
- The difference from the baseline  

Use the results to identify edge cases, bugs, API weaknesses, and missing validations.

---

## You’re done
From a single cURL request, Rentgen gives you full visibility into API behavior — without scripting and without manual test writing.

[Read more API stories in Rentgen API stories page](https://rentgen.io/api-stories/) 


Give a [star](https://github.com/LiudasJan/Rentgen/stargazers) if you like a tool and idea.