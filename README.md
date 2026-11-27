# Meta App Review Checklist

A practical, field checklist for SaaS founders who need **Facebook Page** and **Instagram Graph API** permissions approved through [Meta App Review](https://developers.facebook.com/docs/resp-plat-initiatives/app-review/introduction/).

Most first submissions fail for operational reasons, not because the product is invalid: the screencast skips a scope, test credentials block the reviewer, or a requested permission never appears in a live UI flow. This checklist is the package I use when preparing (or repairing) a submission.

Maintained by **[Qing Wang (XVSoft)](https://xvsoft.dev)** — Meta & TikTok API Approval Expert. Companion long-form guide: [Meta App Review Approval Checklist (2026)](https://xvsoft.dev/blog/meta-app-review-checklist-2026/).

> Meta's policies and dashboard labels change. Before you submit, re-read the official [Screen Recordings](https://developers.facebook.com/docs/app-review/submission-guide/screen-recordings/), [Common Mistakes](https://developers.facebook.com/docs/app-review/submission-guide/common-mistakes/), and [Permissions Reference](https://developers.facebook.com/docs/permissions) guides. This repo does not replace those documents.

---

## The problem

Meta App Review is often the last bottleneck before a social scheduler, AI inbox, or analytics dashboard can leave Development mode and serve real customers.

Reviewers will **try to reproduce your screencast**. If they cannot access the app, cannot log in, or cannot verify that each requested permission is actually used in a completed user-facing flow, that permission — or the entire submission — is rejected. Official guidance is explicit: only request permissions your app **currently** needs, and include a screen recording for **every** permission and feature in the submission.

---

## How to use this checklist

Work top to bottom. Do not submit until every box is checked. If you were already rejected, start at [Common rejection causes](#common-rejection-causes) and then [How to resubmit](#how-to-resubmit).

---

## 1. Finish the product before you submit

Meta's [common mistakes](https://developers.facebook.com/docs/app-review/submission-guide/common-mistakes/) list is short and unforgiving. Confirm all of the following:

- [ ] Development of the flows you are submitting is **complete**. The app looks ready for end users, not like a prototype still being changed.
- [ ] The app is **publicly accessible** from outside your office or VPN. If reviewers cannot open it, the **entire submission** is rejected.
- [ ] Facebook Login / Facebook Login for Business / Business Login for Instagram (whichever you use) is easy to find and actually works.
- [ ] You are not requesting a permission you "might need later." You can file a **new, incremental** App Review after the next feature ships.
- [ ] You did **not** create a fake Facebook account for testing. Fake accounts violate Platform Policy and can get the whole submission rejected. If you need a Facebook identity, create a [Facebook Test User](https://developers.facebook.com/docs/resp-plat-initiatives/appreview/tutorial/rejection-guide/) in the App Dashboard.

---

## 2. Request only permissions you can visually demonstrate

Audit every scope against a **live, clickable UI flow**. If a permission is not used on screen, remove it before you submit.

Write a one-line, user-facing purpose for each remaining scope (not "we need this for our backend"). Then confirm that purpose appears in both:

1. The **permission justification** in the App Review form, and
2. The **screencast** and reviewer test steps.

You can always add scopes later. Shipping a thin, demonstrable first approval is faster than bundling unused permissions.

### Common SaaS permissions

The scopes below are the ones I most often prepare for social and messaging products (including published approvals such as **Feed Forge X** and **NextChatAi**). Check each scope's official **allowed usage** in the submission form and in the [Permissions Reference](https://developers.facebook.com/docs/permissions) before you request it. Do not treat this table as permission to request a scope you do not actually use.

| Permission | Typically demonstrated by showing… |
| --- | --- |
| `pages_show_list` | The user seeing / selecting from the Facebook Pages they manage. |
| `pages_manage_posts` | The user creating, editing, or deleting a Page post from your app, then confirming it on the live Page. |
| `pages_manage_metadata` | The user updating Page settings or metadata, or your app subscribing the Page to webhooks — only if that is a real product action. |
| `pages_read_engagement` | The user viewing Page-owned content or Page engagement / insights data in your UI. |
| `pages_read_user_content` | The user reading user-generated content on the Page (for example comments) inside your app. |
| `pages_manage_engagement` | The user creating, editing, or deleting Page comments / moderating engagement from your app. |
| `pages_messaging` | The user sending and/or receiving a Page Messenger conversation through your app (end to end, including the result in Inbox). |
| `instagram_basic` | The connected Instagram professional account's basic profile or media being read and shown in your UI (often a dependency of other Instagram permissions). |
| `instagram_content_publish` | The user publishing a post or reel to Instagram from your app, then confirming it on the live Instagram account. |
| `instagram_manage_comments` | The user reading and moderating Instagram comments from your app. |
| `instagram_manage_messages` | The user sending and/or receiving Instagram Direct messages from your app. |
| `business_management` | The user selecting or managing Business Manager assets that your product genuinely needs — not as a "just in case" add-on. |

**Instagram note:** Graph API publishing and messaging usually require an Instagram **professional** account (Business or Creator) linked to a Facebook Page. Show that linkage in the test account and in the screencast if the flow depends on it.

**Multi-tenant note:** If your SaaS connects to **other businesses'** Pages, Instagram accounts, or WhatsApp assets, you may also need [Meta Business Verification and Tech Provider / Access Verification](https://xvsoft.dev/blog/meta-tech-provider-onboarding-verified-bm-guide/). That is a separate track from permission App Review. Do not assume App Review approval alone makes client onboarding compliant.

---

## 3. Write reviewer-ready permission justifications

The screencast shows *how to test*. The form explains *why the app needs the permission*. Official docs are clear: recordings do not have to explain the "why" — the submission form will ask for it.

For **each** permission or feature:

- [ ] You checked the box agreeing to that permission's **allowed usage**, and your product actually matches it.
- [ ] The justification names a **user-facing outcome** (publish a scheduled post, reply to a customer message, moderate comments), not generic "automation," "analytics later," or "AI training."
- [ ] The justification matches the exact buttons and screens in your app and in the screencast.
- [ ] Unused scopes have been removed from the submission (and from the Login / Login for Business configuration you will show).

A compact pattern that stays easy for reviewers to verify:

> When a connected user clicks **[exact button label]** in **[exact screen name]**, our app uses `[permission]` to **[specific action]**. The screencast shows this flow and the result on the live Facebook Page / Instagram account.

---

## 4. Record reviewer-proof screencasts

A weak screencast is the most common reason a valid app is rejected. Meta reviewers use your recording as a map. If they cannot follow it to verify a permission, that permission is not approved.

Official requirements and best practices from Meta's [Screen Recordings guide](https://developers.facebook.com/docs/app-review/submission-guide/screen-recordings/):

- [ ] There is a recording (or a clearly labeled section) for **every** permission and feature in the submission. A missing recording means that scope will not be approved.
- [ ] The app UI language is **English** if possible. If not, add captions or tooltips that explain what is happening.
- [ ] Non-obvious buttons or UI are explained on screen (captions / annotations). Reviewers will not listen to audio — **omit narration audio**.
- [ ] You start **logged out**. Capture the complete login journey from logged-out to logged-in. If users can create an account and log in *without* Facebook Login, record that flow as well, then record connecting Facebook / Instagram later.
- [ ] You capture the complete **authorization** flow: the business login button (if you use Facebook Login for Business or Business Login for Instagram), the consent dialog with the **exact scopes** you are requesting, and Page / Instagram account selection where it applies.
- [ ] For each permission, you show **data usage**: the user accessing data or performing the action that requires the permission, **and** what your app does with that data. Example from Meta: select a Page, create a post, publish it, then view the published post on the Page.
- [ ] After the in-app action, you open the **live Facebook Page, Messenger Inbox, or Instagram account** and confirm the result actually landed.
- [ ] The browser **URL bar** is visible when this is a web app, so reviewers can see they are on your real domain.

Practical recording tips (also from Meta, plus a few that consistently help reviewers finish in a few minutes):

- Record in **1080p** or better, in a full-screen app or a tightly cropped window.
- Lower display width to **1440px or less**, enlarge the mouse cursor, and prefer mouse clicks over hidden keyboard shortcuts.
- Use annotations or zooms to mark the moment a specific permission is used.
- Keep cuts minimal. Do not jump over OAuth, Page selection, or the live confirmation step.
- If you submit multiple recordings, name them after the permission they demonstrate (for example `pages_messaging.mp4`).

A reliable shot list for a web SaaS:

1. Open the app (URL bar visible), logged out.
2. Sign in to the app (your own auth, if any).
3. Click **Continue with Facebook / Instagram** and show the consent dialog, including the requested scopes.
4. Select the Facebook Page and/or Instagram professional account inside your dashboard.
5. Perform the live action (publish, read comments, reply to a message, and so on).
6. Open the live Facebook / Instagram surface and confirm success.
7. Repeat 5–6 for every remaining permission, or use a dedicated recording per permission if the flows are long.

---

## 5. Prepare zero-friction test accounts

Reviewers spend only a few minutes on each app. A paywall, expired magic link, email verification loop, or 2FA prompt is enough for a rejection.

- [ ] Provide a **dedicated demo account** for your app (if you have your own login). Confirm the email and password work from a **clean browser / incognito window, off your internal network**.
- [ ] The demo account has **no paywall**, no trial-expired state, no forced onboarding quiz, and **no 2FA**.
- [ ] The account already has access to a test Facebook Page and, if you request Instagram scopes, a linked Instagram professional account with sample content (a post, a comment, or a message thread — whatever your scopes require).
- [ ] If Facebook identity is required, use an App Dashboard **Test User** (or a real account you control). Do not create a fake Facebook account.
- [ ] Re-run the **entire screencast path yourself** with only the credentials you will paste into App Verification Details.

---

## 6. Confirm App Dashboard and public policy URLs

Complete App Settings before you submit. Broken policy or callback URLs are a frequent, avoidable failure.

- [ ] **App icon**, app name, and category are set and look like a finished product.
- [ ] **Privacy Policy URL** is public, returns HTTP `200`, and actually describes how you use Meta data.
- [ ] **Data deletion** instructions URL and/or an HTTPS [data deletion request callback](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/data-deletion-callback) is configured. Users must be able to request deletion of their data.
- [ ] **App domains**, valid OAuth redirect URIs, and (if used) the deauthorize callback are correct.
- [ ] The Privacy Policy, data deletion, and app domain URLs work in an incognito window without authentication.
- [ ] For messaging products, webhook subscriptions are active and verify correctly, and the test Page can receive a message during review.
- [ ] If you do business in the EU, provide Data Protection Officer contact information where the dashboard asks for it.

---

## 7. Write numbered reviewer instructions

Put these in **App Verification Details** / reviewer instructions. Match the **exact button labels** in your UI. Four to eight numbered steps beat a long essay.

Template:

1. Open `https://your-app.example.com` (use a clean browser).
2. Sign in with: `demo@example.com` / `[password]`. (No 2FA. Skip any billing screen.)
3. Click **Connect Facebook**, approve the login, and select the Page named **[Page name]**.
4. Go to **[Screen]** → click **[Button]** to [action that uses permission A].
5. Confirm the result at **[where to look in your app]** and on the live Page / Instagram account.
6. Repeat for permission B, C, … with the same account.

- [ ] Instructions mention every requested permission and where to click.
- [ ] Credentials in the form match the account used in the screencast.
- [ ] You include both your app login (if any) **and** any notes the reviewer needs about the test Page / Instagram account.

---

## 8. Submit

When the package is complete:

1. In the App Dashboard, open **Review → App Review** (or the current equivalent) and start the submission.
2. Finish App Settings if the dashboard still flags missing icon, Privacy Policy, or category.
3. Request only the permissions you audited in section 2. Remove the rest.
4. For each permission: agree to allowed usage, paste the justification, and upload the matching screencast.
5. Paste reviewer instructions and test credentials into App Verification Details.
6. Submit, then **do not change the live demo environment** until you have a decision. Mid-review deploys are a common way to break a path the reviewer is testing.

---

## Common rejection causes

These are the failure modes I see most often, aligned with Meta's official rejection and common-mistake guidance. I am quoting official Meta wording only where it appears in their docs — I have not invented reviewer phrases.

| What happens | Typical cause | What to fix before resubmitting |
| --- | --- | --- |
| Entire submission rejected because the app could not be accessed | App down, behind a VPN, geo-blocked, or login / Facebook Login cannot be found or fails | Put a stable demo URL on the public internet and re-test Facebook Login in incognito |
| A permission is not approved because it was not shown | No screencast, or the recording never uses that scope | Add a recording that shows grant + live use + result on Facebook / Instagram |
| Official: *"We are unable to verify the permission(s) requested while testing your app"* | Reviewer could not reproduce the screencast for one or more scopes | See [How to resubmit](#how-to-resubmit). Rebuild the path so a stranger can follow it with only your instructions |
| Official: *"The test credentials that you provided do not work"* | Wrong password, expired invite, paywall, 2FA, or credentials that only work on your network | Reset a dedicated demo account and verify it off-network |
| Submission looks incomplete | Product still in development, placeholder copy, broken screens | Finish the flow, then record a new screencast |
| Requested a permission "for later" | Scope is in Login config or the form but has no UI | Remove it; submit it later as an incremental review |
| Fake Facebook account | Test identity violates Platform Policy | Switch to a [Facebook Test User](https://developers.facebook.com/docs/resp-plat-initiatives/appreview/tutorial/rejection-guide/) or a real account you control |
| Justification / screencast mismatch | Form text describes a flow the video and UI do not show | Rewrite the justification to the shipped UI, or ship the missing UI and re-record |
| Policy or callback URL fails | Privacy Policy, data deletion URL, or domain returns an error or a login wall | Serve public `200` responses and re-check in incognito |

Vague outcomes such as "we could not verify your use case" almost always collapse into one of the rows above: the reviewer could not complete the same path you think you recorded.

---

## How to resubmit

Follow Meta's [App Verification Details rejection guide](https://developers.facebook.com/docs/resp-plat-initiatives/appreview/tutorial/rejection-guide/) rather than guessing.

If you were told the reviewer **could not verify the requested permission(s)**:

1. Finish any remaining development. Do not resubmit a moving target.
2. Create or refresh a Test User (or your app demo account) and personally reproduce the experience **exactly** as the screencast shows.
3. If you *can* reproduce it, the usual gap is the written instructions or the credentials. Correct the App Verification Details and include the working email and password.
4. If the screencast is stale or incomplete, record a new, accurate one, then update the instructions and credentials to match.
5. Resubmit only after you have walked the new package in an incognito window with no personal sessions.

If you were told **the test credentials do not work**:

1. Confirm the app is complete and reachable externally.
2. Create a fresh demo user and sign in with it from outside your network.
3. Put those exact credentials in App Verification Details and resubmit.
4. Remember: do not create a new fake Facebook account. Use a Facebook Test User if the test identity must be a Facebook login.

Read the rejection notes line by line. Fix only what is wrong, but **re-test the whole path** — reviewers will start from login again.

---

## Related guides and official docs

**On xvsoft.dev**

- [Meta App Review Approval Checklist (2026)](https://xvsoft.dev/blog/meta-app-review-checklist-2026/)
- [Meta App Review & Permissions Approval service](https://xvsoft.dev/services/meta-app-review/)
- [Meta Tech Provider onboarding and Business Verification guide](https://xvsoft.dev/blog/meta-tech-provider-onboarding-verified-bm-guide/)
- [Portfolio and case studies](https://xvsoft.dev/portfolio/) (includes Feed Forge X and NextChatAi)

**Official Meta documentation**

- [App Review introduction](https://developers.facebook.com/docs/resp-plat-initiatives/app-review/introduction/)
- [Screen recordings](https://developers.facebook.com/docs/app-review/submission-guide/screen-recordings/)
- [Common mistakes](https://developers.facebook.com/docs/app-review/submission-guide/common-mistakes/)
- [Rejection guide (App Verification Details)](https://developers.facebook.com/docs/resp-plat-initiatives/appreview/tutorial/rejection-guide/)
- [Permissions reference](https://developers.facebook.com/docs/permissions)
- [Data deletion request callback](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/data-deletion-callback)

---

## License

This checklist is released under the [MIT License](LICENSE).

---

## Author

**Qing Wang (XVSoft)** — Meta & TikTok API Approval Expert, also working on global customs data and Instagram / web scraping.

- Website: [https://xvsoft.dev](https://xvsoft.dev)
- Email: [hello@xvsoft.dev](mailto:hello@xvsoft.dev)
- Fiverr: [@xvsoft](https://www.fiverr.com/xvsoft?public_mode=true) (Level 2, 4.9★, 88+ reviews)

If a submission has already been rejected, or you want the screencast, permission copy, test account, and Business Verification checked before you submit, you can request a review via [the Meta App Review service page](https://xvsoft.dev/services/meta-app-review/) or email [hello@xvsoft.dev](mailto:hello@xvsoft.dev).
