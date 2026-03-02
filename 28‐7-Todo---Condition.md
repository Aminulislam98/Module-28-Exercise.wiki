### 🔵 28-7 Todo + Condition

API:
https://jsonplaceholder.typicode.com/todos


✅ Exercise
	•	প্রথম ২০টা todo দেখাও
	•	completed true হলে সবুজ লেখো
	•	false হলে লাল লেখো
🧠 কী করতে হবে (একদম সহজভাবে)

এই API থেকে todos আনবে:
https://jsonplaceholder.typicode.com/todos

তারপর—
	1.	প্রথম ২০টা todo নেবে (slice(0, 20))
	2.	UI তে প্রতিটা todo এর title দেখাবে
	3.	completed === true হলে লেখার রঙ সবুজ
	4.	completed === false হলে লেখার রঙ লাল

✅ HTML (একটা container)

<div id="todoList"></div>



✅ JS (fetch + ২০টা + condition)

const url = "https://jsonplaceholder.typicode.com/todos";

fetch(url)
  .then((res) => res.json())
  .then((todos) => {
    const first20 = todos.slice(0, 20);
    renderTodos(first20);
  });

// ✅ UI function (fetch থেকে আলাদা)
function renderTodos(todos) {
  const todoList = document.getElementById("todoList");
  todoList.innerHTML = "";

  todos.forEach((todo) => {
    const p = document.createElement("p");
    p.innerText = todo.title;

    // ✅ condition: completed true/false অনুযায়ী রঙ
    if (todo.completed === true) {
      p.style.color = "green";
    } else {
      p.style.color = "red";
    }

    todoList.appendChild(p);
  });
}


🔎 Hint মনে রাখো
	•	todo.completed শুধু true/false
	•	if/else = condition logic
	•	slice(0, 20) = প্রথম ২০টা item

🎯 কেন practice?

Condition না জানলে logic কাজ করবে না।