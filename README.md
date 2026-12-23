# Hey, I’m Avtan 👋

I build web apps with **React and TypeScript**. Sometimes that means drawing a chart that updates as data arrives. Sometimes it means changing the API so the browser has less work to do.

### From the factory floor to the browser

At Siemens, I built dashboards that showed what industrial equipment was doing in real time.

```mermaid
flowchart LR
  A[Equipment] --> B[Node.js]
  B -->|WebSocket| C[React dashboard]
  C --> D[Live charts]
  style B fill:#134e4a,color:#ccfbf1,stroke:#14b8a6
  style D fill:#312e81,color:#e0e7ff,stroke:#818cf8
```

The tricky part was keeping the page responsive while new readings kept coming in. I moved work off the main thread with Web Workers and drew the charts using D3 and Canvas.

At ING, I work on banking apps. One thing I’ve built there is a way to generate TypeScript clients from OpenAPI specs so frontend and backend developers can start work in parallel.

---

🏆 **WorldSkills International Champion** · Industrial Systems Programming · 2019
