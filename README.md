# Naqa (نقاء) — High-Performance Chromium Productivity Extension

**Platform:** Chrome Manifest V3 • **Focus:** Zero-Latency Request Filtering • DOM Control • Automated Releases • **Case Study:** [LinkedIn Post](https://www.linkedin.com/posts/wegdan-mohammed-al-shaibani-666426147_aevaeuaeqabraepaesaenaehaesaepaeuaepaes-aepaesaesaeuaeqaeyaerabraepaesaeyaeraeyaer-activity-7437974027161362432-aJ4_)

---

## English Overview

**Naqa (نقاء)** is a lightweight, high-performance **Chrome Manifest V3 extension** engineered for network-level telemetry filtering, dynamic DOM mutation controls, and distraction-free browsing.

### Architectural Highlights
- **Zero-Latency Interception:** Uses `declarativeNetRequest` and `MAIN` world script injection to minimize client-side streaming overhead.
- **Efficient Service Worker Design:** Batch-queue mechanisms optimize asynchronous local storage and keep background memory footprint minimal.
- **Dynamic DOM Controls:** Reliable MutationObserver patterns handle single-page app transitions cleanly.
- **Release Engineering:** Managed CI/CD pipelines, automated regression testing, and Chrome Web Store release workflows.

```mermaid
flowchart LR
    REQ[Network Requests] --> DNR[declarativeNetRequest<br/>Rule Engine]
    DNR --> SW[Service Worker<br/>Batch-Queue Storage]
    DOM[SPA Page DOM] --> OBS[MutationObserver<br/>Controls]
    SW --> UI[Popup Dashboard<br/>Live Metrics]
```

### Core Tech Stack
`Chrome Manifest V3` • `JavaScript (ES6+)` • `declarativeNetRequest` • `Service Workers` • `DOM Mutation Observers` • `CI/CD`

---

<div dir="rtl" align="right">

## نبذة بالعربية — إضافة نقاء (Naqa) لمتصفح كروم

إضافة إنتاجية عالية الأداء مبنية على معيار **Chrome Manifest V3** لتصفية طلبات التتبع والإعلانات على مستوى الشبكة، والتحكم الديناميكي في عناصر الصفحة لتجربة تصفح نظيفة وسريعة.

### أبرز المزايا الهندسية
- **اعتراض فوري للطلبات:** الاعتماد على `declarativeNetRequest` لتقليل استهلاك الذاكرة وتسريع تحميل الصفحات.
- **إدارة ذكية للحالة:** استخدام Service Workers مع آلية Batch-Queue لتحسين التخزين المحلي غير المتزامن.
- **التكامل المستمر والنشر:** خطوط `CI/CD` واختبارات انحدار آلية (Regression Testing) وإطلاقات منظمة على متجر كروم.

</div>
