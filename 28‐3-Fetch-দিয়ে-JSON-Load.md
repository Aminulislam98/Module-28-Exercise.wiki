
### 28-3 Fetch দিয়ে JSON Load

🧠 সহজ বোঝা

fetch = server থেকে data আনা।
✅ Exercise

Users API fetch করো।

ধাপ:
1.	fetch লিখো
2.	response.json() করো
3.	console.log(data) করো
UI না বানাও।


🎯 কেন practice?
API কাজ করছে কিনা আগে console এ দেখতে হবে

🧠 Briefly: কীভাবে করবে (একদম সহজ)
	•	fetch(url) দিয়ে সার্ভার থেকে ডাটা আনবে (এটা Promise দেয়)
	•	response.json() দিয়ে ডাটাকে JSON এ convert করবে
	•	তারপর console.log(data) দিয়ে Console এ দেখবে
	•	UI লাগবে না, শুধু Console output দেখাই লক্ষ্য

✅ Code Hint (Solve করার জন্য)

// 1) URL রাখো
const url = "https://jsonplaceholder.typicode.com/users";

// 2) fetch করো
fetch(url)
  .then((response) => response.json())   // 3) JSON বানাও
  .then((data) => console.log(data));    // 4) Console এ দেখাও

👉 চেক করার টিপস:
Console এ যদি Array(10) বা user list দেখো, তাহলে ঠিক আছে।