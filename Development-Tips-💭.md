# React Router

The original way to set up routing (that's still showed in some [examples](https://github.com/remix-run/react-router/tree/dev/examples/basic)) was to add `Route` components inside the root `App` component:

```tsx
/* App.tsx */

import { Routes, Route, Outlet, Link } from "react-router-dom";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Root />}>
        <Route path="projects" element={<ProjectsList />}>
          <Route path=":projectId" element={<ProjectPage />} />
        </Route>
      </Route>
    </Routes>
  );
}

function Root() {
  return (
    <div>
      <nav>
        <ul>
          <li>
            <Link to="/">Home</Link>
          </li>
          <li>
            <Link to="/projects">Projects</Link>
          </li>
        </ul>
      </nav>

      <Outlet />
    </div>
  );
}
```

But this causes a waterfalling _render+fetch chain_ that increases loading time, especially when each component fetches some data.

The better approach is to create the router _outside_ of the React component tree by defining it in the `main` file using the `createBrowserRouter` function and the `RouterProvider` element:

```tsx
/* main.tsx */

import * as React from "react";
import * as ReactDOM from "react-dom/client";
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import "./index.css";

const router = createBrowserRouter([
  {
    path: "/",
    element: <Root />,
    children: [
      {
        path: "projects",
        element: <Projects />,
        children: [
          {
            path: ":projectId",
            element: <ProjectPage />,
          },
        ],
      },
    ],
  },
]);

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
);
```

This solution allows data to be fetched in parallel, eliminating slow render+fetch chains. The good news is that this is the method shown in the official [tutorial](https://reactrouter.com/en/main/start/tutorial).

You can read more in [this](https://remix.run/blog/remixing-react-router) blog post.

# Maps

Ways to optimize and speed up web maps:

- [At the GeoJSON data layer](https://docs.mapbox.com/help/troubleshooting/working-with-large-geojson-data/)
- [At the Mapbox/Maplibre application layer](https://docs.mapbox.com/help/troubleshooting/mapbox-gl-js-performance/)