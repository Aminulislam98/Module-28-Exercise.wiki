### 🔵 28-6 Post Card + CSS

🧠 সহজ বোঝা

Data সুন্দরভাবে দেখাতে structure দরকার।

✅ Exercise

প্রতি post এর জন্য:
•Title
•Body
একটা simple card বানাও CSS দিয়ে।

নিচে 28-6 টা কি করতে হবে—একদম ডিটেইলে, কিন্তু beginner-friendly ভাবে দিলাম (কোড না গুলিয়ে, স্টেপ ধরে)।


✅ তোমার লক্ষ্য (Goal)

API থেকে posts আনবে, তারপর প্রতিটা post কে ওয়েবপেজে একটা করে card বানিয়ে দেখাবে।

একটা card এর ভিতরে থাকবে:
	•	Title (post.title)
	•	Body (post.body)

আর CSS দিয়ে card টা পরিস্কার/সুন্দর করে দেখাবে।


🧩 Step-by-step কী করবে

Step 1: HTML এ একটা container div বানাও
	•	এই div এর ভিতরে সব card বসবে
	•	উদাহরণ: id="postContainer"

Step 2: CSS এ card-এর ডিজাইন ঠিক করো

তুমি যেসব জিনিস দেবে:
	•	card এর চারপাশে border
	•	একটু padding (ভিতরের space)
	•	একটু margin/gap (card এর মধ্যে দূরত্ব)
	•	হালকা background
	•	হালকা shadow (optional)
	•	title বড় / bold

👉 লক্ষ্য: দেখলেই যেন “কার্ড” মনে হয়।

Step 3: JS দিয়ে API fetch করো
	•	fetch(url)
	•	.then(res => res.json())
	•	.then(posts => ...)

Step 4: ১০টা limit (optional কিন্তু ভাল)
	•	posts.slice(0, 10) দিয়ে প্রথম ১০টা নাও
(তোমার আগের মডিউলের মতো)

Step 5: আলাদা function বানাও (clean code)
	•	renderPosts(posts) নামে function করো
	•	fetch থেকে data পাওয়ার পর renderPosts(first10) পাঠিয়ে দাও

Step 6: renderPosts এর ভিতরে loop করে card বানাও

প্রতিটা post এর জন্য:
	1.	div বানাও (এইটাই card)
	2.	card এ একটা h3/h2 (title এর জন্য)
	3.	card এ একটা p (body এর জন্য)
	4.	card এ class দাও: class="post-card"
	5.	container এ append করো

👉 এখানে “structure দরকার” মানে:
title আলাদা element, body আলাদা element।
সব এক লাইনে লেখা না।

✅ কীভাবে বুঝবে কাজ ঠিক হয়েছে?

•পেজে অনেকগুলো card দেখাবে
•প্রতিটা card এ:
•উপরে title
•নিচে body
•card গুলো সুন্দর gap সহ থাকবে (CSS কাজ করবে)

সাধারণ ভুল (Avoid)
	•	container div না বানিয়ে body তে সব ঢুকানো
	•	innerHTML += দিয়ে সব একসাথে লিখে গুলিয়ে ফেলা
	•	CSS class না দিয়ে random style করা
	•	title/body আলাদা element না করা

যদি চাও, আমি 28-6 এর full HTML + CSS + JS template “গ্রুপে পোস্ট করার মতো” করে সাজিয়ে দিতে পারি (নাম, কমেন্ট, পরিষ্কার structure সহ)।
🎯 কেন practice?

Real project এ UI গুরুত্বপূর্ণ।