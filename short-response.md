# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**

`useEffect` lets you run a side effect, after React renders the component. The dependency array controls when it re-runs: with no array `(useEffect(sideEffect))`, it runs after every render; with an empty array `(useEffect(sideEffect, []))`, it runs only once when the component first mounts; with a value in the array `(useEffect(sideEffect, [currentUser]))`, it runs on mount and again any time currentUser changes.

---

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

`useEffect` expects its **callback** to either return nothing or return a cleanup function, but **async** functions always return a Promise, which React doesn't know how to handle. The fix is to define the async function inside a regular callback and call it immediately.

---

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

The **refetch-after-write** pattern means that after a mutating request (`POST`, `PATCH`, `DELETE`), you call the server again to get the updated list rather than manually updating local state. The reason is that the server is the source of truth, it may add fields like `id`, `createdAt`, or apply validation transforms that your frontend doesn't know about. If you just update the array locally, your state could differ from what's actually in the database. Refetching guarantees your UI always reflects the real data.

---

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**

1. Without a proxy, `fetch('/api/entries')` sends the request to the same origin as the React app `http://localhost:5173` which has no /api routes, so it would 404.
2. The Vite proxy intercepts any request matching a pattern (like `/api`) and forwards it to the Express server at `http://localhost:8080`. So our React code can write simple relative URLs without hardcoding the backend port, and Vite handles the routing behind the scenes during development.
3. In production, the Express server typically serves the built React files itself, so both the frontend and backend run on the same origin and port. There's no cross-origin mismatch, so relative URLs like `/api/entries` naturally hit the Express server directly.

---

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**

The dependency array is missing in `useEffect`, with no second argument it runs after every render, so clicking the counter or any other state change triggers the fetch even though `query` didn't change. But simply passing `[query]` to our `useEffect` would create another issue since the value of `query` changes on every keystroke, so we could track a different state that only changes when the search button is clicked, and pass that as our second argument in `useEffect`, this would only fire the fetch again when a new `query` is submitted.

---
