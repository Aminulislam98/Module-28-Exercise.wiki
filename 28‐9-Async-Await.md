### 🔵 28-9 Async Await + Debugger

🧠 সহজ বোঝা

Async/Await = cleaner way to fetch
Debugger = code থামিয়ে দেখা

✅ Exercise

১. fetch async/await দিয়ে লেখো
২. debugger ব্যবহার করো
৩. step by step দেখো
নিশ্চয়—এই কোডটা একদম সহজ বাংলায় বুঝিয়ে দিচ্ছি, লাইন বাই লাইন।

async function loadUsers() {
  const url = "https://jsonplaceholder.typicode.com/users";

  const res = await fetch(url);
  const data = await res.json();

  console.log(data);
}

loadUsers();

1) async function loadUsers() { ... }
	•	loadUsers নামে একটা function বানালাম।
	•	async মানে: এই function এর ভিতরে আমরা await ব্যবহার করতে পারবো।
	•	await ব্যবহার করলে কোডটা “লাইন ধরে” পড়া সহজ হয়।

2) const url = ".../users";
	•	API link টা url ভ্যারিয়েবলে রাখলাম।
	•	যাতে বারবার লিংক লিখতে না হয়।

3) const res = await fetch(url);
	•	fetch(url) মানে: এই URL থেকে data আনতে বললাম।
	•	await মানে: fetch শেষ না হওয়া পর্যন্ত অপেক্ষা করো।
	•	fetch শেষে যা আসে সেটা res (response) এ থাকে।
	•	res এর ভিতরে data “ready” আছে, কিন্তু এখনো JS array/object হয়নি।

4) const data = await res.json();
	•	res.json() মানে: response এর JSON ডাটাকে JavaScript এ ব্যবহারযোগ্য বানানো (array/object)।
	•	await মানে: JSON বানানো শেষ না হওয়া পর্যন্ত অপেক্ষা করো।
	•	শেষ হলে আসল data data ভ্যারিয়েবলে চলে আসে।

5) console.log(data);
	•	এখন data তে পুরো users list আছে।
	•	তাই console এ দেখালাম।

6) loadUsers();
	•	function টাকে কল না করলে কিছুই চলবে না।
	•	তাই শেষে কল করা হয়েছে।

মনে রাখার মতো (One line)

fetch ডাটা আনে → res.json() ডাটা JS এ usable করে → console.log দেখায়।
// ✅ Users data আনার function (async/await ব্যবহার করে)
async function loadUsers() {
  // 1) API link (কোথা থেকে data আনবো)
  const url = "https://jsonplaceholder.typicode.com/users";

  // 2) fetch = server থেকে data আনা
  // await = fetch শেষ না হওয়া পর্যন্ত অপেক্ষা করো
  const response = await fetch(url);

  // 3) response.json() = JSON text কে JavaScript array/object বানায়
  // await = convert শেষ না হওয়া পর্যন্ত অপেক্ষা করো
  const users = await response.json();

  // 4) এখন users হলো আসল data (array)
  console.log(users);

  // 5) চাইলে প্রথম user এর নামও দেখতে পারো (optional)
  // console.log(users[0].name);
}

// ✅ function চালু করা (call না করলে কিছু হবে না)
loadUsers();

একদম সহজ ব্যাখ্যা (Bangla)
	•	async দিলে await ব্যবহার করা যায়
	•	await fetch(url) = data আসা পর্যন্ত অপেক্ষা
	•	await response.json() = data কে JS array/object বানানো
	•	শেষে console.log(users) = data দেখানো
