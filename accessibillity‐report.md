# Accessibillity report

## Audit tools:

### Accessibility Audit tab in the Google Chrome dev tools

Unfortunately, I couldn't find the audit tab in my dev tools, but I was using a report from LightHouse (probably it's a replacement for audit from Google).

<img width="753" alt="Screenshot 2024-01-30 at 22 15 59" src="https://github.com/yurassic/accessibility-training/assets/10263616/a1142b15-3125-403e-984d-79b3ca751467">

Also, here is part of accessibility tree in Chrome:

<img width="747" alt="Screenshot 2024-01-30 at 22 16 25" src="https://github.com/yurassic/accessibility-training/assets/10263616/e5a6a20a-dcea-411a-b15d-48c8a5f5d26b">

### Axe plugin in Google Chrome

I use it instead of Siteimprove, as I already have it installed in my Chrome

<img width="1504" alt="Screenshot 2024-01-30 at 22 33 52" src="https://github.com/yurassic/accessibility-training/assets/10263616/b9e29bc1-3e38-4363-a20e-7860f93d1193">
<img width="982" alt="Screenshot 2024-02-04 at 16 55 14" src="https://github.com/yurassic/accessibility-training/assets/10263616/09e64b41-f615-4531-82e9-b591e79f97d4">


### Wave plugin in Google Chrome

<img width="371" alt="Screenshot 2024-01-30 at 22 39 34" src="https://github.com/yurassic/accessibility-training/assets/10263616/9c92c878-9cc1-488a-b25c-0828b2d564c7">

### Other issues:

#### Issue with lang
Full HTML has English set as the main language, but we use Ukrainian for one element but the lang attribute is missed here.
<img width="596" alt="Screenshot 2024-02-03 at 18 06 43" src="https://github.com/yurassic/accessibility-training/assets/10263616/24e5aee9-5627-45b7-927f-32d12287d5fd">
<img width="157" alt="Screenshot 2024-02-03 at 18 06 51" src="https://github.com/yurassic/accessibility-training/assets/10263616/e5484f5c-8df5-4dce-8c0b-f808396811f9">

Violates: 
* https://www.w3.org/TR/WCAG22/#language-of-parts

#### Issue with links
We use `div` as content for `a` elements which break focusing logic, potentially it could affect link context.
<img width="899" alt="Screenshot 2024-02-04 at 13 49 46" src="https://github.com/yurassic/accessibility-training/assets/10263616/cd6bc963-56ed-44e9-906a-3b846e78a7d8">

Violates: 
* https://www.w3.org/TR/WCAG22/#focus-visible
* https://www.w3.org/TR/WCAG22/#link-purpose-link-only

#### Issue with landmark
Usage of `div` tag instead of semantic `header` (landmark) tag.
Also, we have 2 `h1` tags on the page, which could have problems if we do not use them inside landmarks.
<img width="887" alt="Screenshot 2024-02-03 at 18 23 52" src="https://github.com/yurassic/accessibility-training/assets/10263616/a0c6557b-12bb-42f4-addf-840ca0ea3a1d">

Violates:
* https://www.w3.org/TR/WCAG22/#headings-and-labels
* https://www.w3.org/TR/WCAG22/#info-and-relationships

### Summary

Looks like the AXE report is the most accurate because there is the ability to choose WCAG version and standard level (WCAG 2.1 AA). Also, it's possible to filter issues by different levels (8 critical, 8 serious). On the other hand Wave has nice UI presentation and it's possible to interact with the issue and see them directly on the page, but it shows too many issues, even for elements which are not visible.

## Testing with VoiceOver

This title is missed when you navigate with tabs:
<img width="589" alt="Screenshot 2024-01-30 at 23 14 01" src="https://github.com/yurassic/accessibility-training/assets/10263616/b73b946b-79d5-4027-b80d-5ba9f480a21b">

There is one item in the slider in Ukrainian, which could confuse a user:
<img width="644" alt="Screenshot 2024-01-30 at 23 15 55" src="https://github.com/yurassic/accessibility-training/assets/10263616/e6cef70d-7877-4d92-846c-8f0f100c7d40">


