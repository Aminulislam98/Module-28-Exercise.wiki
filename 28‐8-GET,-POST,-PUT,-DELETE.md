### 🔵 28-8 GET, POST, PUT, DELETE

🧠 সহজ বোঝা

GET = data নেওয়া
POST = data পাঠানো
PUT = পুরো update
PATCH = আংশিক update
DELETE = data মুছা

✅ Exercise

POST এর একটা fetch structure লিখো যেখানে থাকবে:
	•	method
	•	headers
	•	body

কাজ করাতে হবে না।

চিন্তা করো না, একদম সহজভাবে বুঝাই 👇

🧠 POST মানে কী?

POST মানে:
👉 আমরা server কে নতুন data পাঠাচ্ছি

GET এ আমরা data নেই
POST এ আমরা data পাঠাই

সহজ উদাহরণ

ধরো তুমি একটা form পূরণ করলে:
	•	title লিখলে
	•	body লিখলে
	•	submit করলে

এই submit করার কাজটাই হলো POST


এবার কোডটা খুব সহজভাবে দেখি

const url = "https://jsonplaceholder.typicode.com/posts";

➡️ এখানে আমরা বলছি data কোথায় পাঠাবো।



const newPost = {
  title: "My title",
  body: "My post body",
  userId: 1,
};

➡️ এটা সেই data যেটা আমরা পাঠাতে চাই।
➡️ এটা এখন JavaScript object।


fetch(url, {

➡️ এবার fetch দিয়ে data পাঠানো শুরু করছি।

  method: "POST",

➡️ এখানে বলছি: এটা POST request।

  headers: {
    "Content-Type": "application/json",
  },

➡️ server কে বলছি:
“আমি JSON format এ data পাঠাচ্ছি”


  body: JSON.stringify(newPost),

➡️ খুব গুরুত্বপূর্ণ 👇
Server JavaScript object বোঝে না।
তাই JSON.stringify() দিয়ে object কে JSON string বানিয়ে পাঠাতে হয়।


এক লাইনে মনে রাখো
	•	method = কী কাজ (POST)
	•	headers = কেমন data পাঠাচ্ছি
	•	body = আসল data


সহজ analogy

GET = দোকান থেকে কিছু নেওয়া
POST = দোকানে কিছু দেওয়া


তুমি চাইলে আমি GET vs POST একদম table দিয়ে clear করে দিতে পারি।

🎯 কেন practice?

Backend এ গেলে লাগবে।