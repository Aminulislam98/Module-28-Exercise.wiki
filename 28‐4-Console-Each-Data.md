### 🔵 28-4 Console Each Data

🧠 সহজ বোঝা

Array এ অনেক object থাকলে loop করতে হয়।

✅ Exercise

Users API থেকে:
	•	সব name console এ দেখাও
	•	সব email console এ দেখাও

forEach ব্যবহার করো।


// ✅ 1) API link: এখান থেকে users data আসবে
const url = "https://jsonplaceholder.typicode.com/users";

// ✅ 2) fetch মানে: server থেকে data আনো
fetch(url)
  // ✅ 3) res = raw response (এটা JS object না)
  // res.json() = JSON text কে JS array/object বানায়
  .then((res) => res.json())

  // ✅ 4) এখন users = আসল data (এটা একটি array)
  .then((users) => {
    console.log("✅ Full users data:", users); // পুরো array দেখার জন্য

    // ✅ 5) forEach fetch-এর ভেতরে না রেখে, আলাদা function এ পাঠালাম
    showNames(users);
    showEmails(users);
  });

/* ✅ Function 1: সব নাম console এ দেখাবে */
function showNames(users) {
  console.log("---- ✅ All Names ----"); // section header
  users.forEach((user) => {
    console.log(user.name);
  });
}

/* ✅ Function 2: সব email console এ দেখাবে */
function showEmails(users) {
  console.log("---- ✅ All Emails ----"); // section header
  users.forEach((user) => {
    console.log(user.email);
  });
}

🎯 কেন practice?

Loop না পারলে data handle করতে পারবে না