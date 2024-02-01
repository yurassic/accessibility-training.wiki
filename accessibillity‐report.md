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


### Wave plugin in Google Chrome

<img width="371" alt="Screenshot 2024-01-30 at 22 39 34" src="https://github.com/yurassic/accessibility-training/assets/10263616/9c92c878-9cc1-488a-b25c-0828b2d564c7">

### Summary

Looks like the AXE report is the most accurate because there is the ability to choose WCAG version and standard level (WCAG 2.1 AA). Also, it's possible to filter issues by different levels (8 critical, 8 serious). On the other hand Wave has nice UI presentation and it's possible to interact with the issue and see them directly on the page, but it shows too many issues, even for elements which are not visible.

## Testing with VoiceOver

This title is missed when you navigate with tabs:
<img width="589" alt="Screenshot 2024-01-30 at 23 14 01" src="https://github.com/yurassic/accessibility-training/assets/10263616/b73b946b-79d5-4027-b80d-5ba9f480a21b">

There is one item in the slider in Ukrainian, which could confuse a user:
<img width="644" alt="Screenshot 2024-01-30 at 23 15 55" src="https://github.com/yurassic/accessibility-training/assets/10263616/e6cef70d-7877-4d92-846c-8f0f100c7d40">


