# ai-app-security-checklist
Security checklist for apps built with AI. Copy and past into your AI.

# Security checklist for apps built with AI

16 checks for apps made with Cursor, Lovable, Bolt, Replit, Claude, Codex, Copilot or v0, plus a test anyone can do
without reading code. It is the list behind every review at [Noddcode](https://noddcode.com), a human code review
service for apps built with AI.

## Start here: the two-account test

Can one of your users see another user's data?

1. Sign up twice in your own app, as user A and user B, in two different browsers. Use made-up data.
2. As A, save something private with the word PINEAPPLE in it. Copy the address of its page and of any file.
3. As B, open those addresses, look through every list and search for PINEAPPLE.
4. Change the id in one of B's own addresses to the id of A's item.
5. Sign out and try A's addresses again.

If A's data shows up, fix that before real people use the app. If it doesn't, that's a good sign, not proof.
[Full steps and what each result means](https://noddcode.com/resources/guides/two-account-test).

## The 16 checks

### Access

- [ ] **1. People can only read and change their own data**<br>Try every route, server action and database query that takes an id. Does it check that the record belongs to the person asking? _(V8 Authorization)_
- [ ] **2. Admin pages and actions check the role on the server**<br>Hiding a button is not a check. Look for admin routes and functions that trust the browser. _(V8 Authorization)_
- [ ] **3. Database rules are on and say what they should**<br>Row level security in Supabase, security rules in Firebase. Check every table the browser can reach, including storage buckets. _(V8 Authorization)_

### Accounts

- [ ] **4. Sign-in, sign-out and sessions are safe**<br>Sessions end on sign-out, tokens are checked on the server, and nothing trusts a user id sent by the browser. _(V6 Authentication, V7 Session Management)_
- [ ] **5. Reset and invite links cannot be guessed or reused**<br>Password reset, magic links, invites and email changes. _(V6 Authentication)_

### Input

- [ ] **6. The server checks what it receives**<br>Types, lengths, allowed values and prices are checked on the server, not only in the form. _(V2 Validation and Business Logic)_
- [ ] **7. Input never builds queries, HTML or commands**<br>Look for raw SQL with values pasted in, dangerouslySetInnerHTML or {@html} with user text, and shell or eval calls. _(V1 Encoding and Sanitization)_
- [ ] **8. Uploaded files are limited and kept apart**<br>Type, size and owner are checked, and one person cannot read or overwrite another's files. Not applicable if there are no uploads. _(V5 File Handling)_

### Secrets

- [ ] **9. No secret keys in the code**<br>Start with the free scan's results, then look for keys it cannot recognize. _(V13 Configuration)_
- [ ] **10. Server-only keys never reach the browser**<br>Service role keys, Stripe secret keys and AI keys must not be in client code or in variables the bundler exposes, such as NEXT_PUBLIC_ or VITE_. _(V13 Configuration)_

### Money

- [ ] **11. Payments are confirmed by the server**<br>Prices come from the server, webhooks are verified, and paid features check a payment the server recorded. Not applicable if nothing is sold. _(V2 Validation and Business Logic)_

### Abuse

- [ ] **12. Costly and sensitive actions have limits**<br>Sign-in, sign-up, password reset, sending email and calling paid APIs such as AI models. _(V2 Validation and Business Logic)_
- [ ] **13. AI features cannot be talked into leaking data or acting for someone else**<br>What reaches the model, what tools it can call, and whose data it can see. Not applicable if there are none. _(V1 Encoding and Sanitization)_

### Running it

- [ ] **14. Errors and logs do not show secrets or other people's data**<br>Error pages, API error messages and what is written to logs. _(V16 Security Logging and Error Handling)_
- [ ] **15. Headers, CORS and cookies are set sensibly**<br>CORS is not open to every site for signed-in requests, cookies are httpOnly and secure, and there is no debug mode in production. _(V3 Web Frontend Security)_
- [ ] **16. Risky packages are named, with the version that fixes them**<br>Start with the free scan's results, and say which ones matter for this app. _(V15 Secure Coding and Architecture)_

Finding nothing doesn't mean an app has no problems.

## Use it with your AI tool

> Go through this checklist for my app. For each item, show me the file and lines that prove it passes or fails. If you
> can't tell, say so. Don't change anything yet.

Check the answer yourself: AI tools can miss problems in code they wrote.

## Suggest a change

Open an issue with the check, why it matters for AI-built apps and a source.

## License

Adapted from the [OWASP Application Security Verification Standard](https://github.com/OWASP/ASVS) 5.0 and shared under
[Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/). You may reuse it on the
same terms. OWASP does not endorse this list or Noddcode.
