# Team project: Task Pro

## Description:

**Task Pro** is a web-based Kanban task planning application that helps users organize their work and manage time effectively. Thanks to its modern interface, dynamic drag-and-drop task management, multi-theme support, and `Google` authorization integration, users can create custom task boards, organize columns, add task cards with color-coded priorities and deadlines, and track upcoming due dates.

![welcome](./src/images/readme/welcome.png)

## Features:

1. **Registration & Google OAuth:**
   - User account registration with `Formik` and `Yup` validation, password visibility toggle, and instant sign-up via `Google` (`@react-oauth/google`).

![registration](./src/images/readme/registration.png)

2. **Login & Persistent Sessions:**
   - Secure login flow with JWT token persistence (`redux-persist`), automatic user session restoration on reload, and `Google` sign-in support.

![login](./src/images/readme/login.png)

3. **Sidebar, Board Personalization & Themes:**
   - Responsive collapsible sidebar (`SideBar`) for creating, editing, switching, and deleting boards, plus user profile editing (`name`, `email`, `password`, and `avatar` upload).
   - Customize each board with a title, **8 SVG icons**, and **15 responsive backgrounds** (`Cloudinary` mobile/tablet/desktop wallpapers).
   - Switch between **3 interface themes** (`Light`, `Dark`, `Violet`) synced with the user profile.

![side-bar](./src/images/readme/side-bar.png)

4. **Dynamic Kanban Board & Drag-and-Drop:**
   - Create, edit, and delete task columns and cards within an interactive horizontal workspace.
   - Assign card titles, descriptions, deadlines (`React DatePicker`), and **4 priority levels** (`Without priority`, `Low`, `Medium`, `High`) with visual deadline bell indicators.
   - Move cards smoothly between columns via **drag-and-drop** (`react-beautiful-dnd`) or a quick column-transfer menu.

![board](./src/images/readme/board.png)

5. **Priority Filtering:**
   - Filter task cards across all board columns by color-coded priority (`Without priority`, `Low`, `Medium`, `High`) or reset with **Show all**.

![filters](./src/images/readme/filters.png)

6. **Quick Support ("Need Help"):**
   - Built-in support modal form (`NeedHelpForm`) with `Formik` & `Yup` validation where users can submit questions or feedback directly to customer support.

![need-help](./src/images/readme/need-help.png)

## Color coding:

- **Task Card Priorities:**
  - Green (`#bedbb0`) — `High` priority
  - Pink (`#e09cb5`) — `Medium` priority
  - Blue (`#8fa1d0`) — `Low` priority
  - Gray (`#656565`) — `Without priority`

## Stages of implementation:

1. **Interface design:**
   - Developing responsive layouts for welcome, authentication, sidebar, Kanban board, card/column modals, profile editor, and theme switcher (`Light`, `Dark`, `Violet`) based on `Figma` prototypes.

2. **Development of functionality:**
   - Implementing global state management in `Redux Toolkit` (`auth`, `boards`, `columns`, `sideBar`) with `redux-persist` token storage.
   - Integrating `Google OAuth 2.0` authorization, `Axios` REST API communication, and `Formik` + `Yup` form validation.

3. **Dynamic interaction & UX:**
   - Integrating `react-beautiful-dnd` for drag-and-drop card movement across columns and `react-toastify` for real-time action feedback.

4. **Testing and optimization:**
   - Conducting functional and responsive testing across mobile (`375px`), tablet (`768px`), and desktop (`1440px`) viewports and validating endpoints via `Postman`.

5. **Launch and support:**
   - Deploying the frontend on `Vercel` and maintaining features based on user feedback.

## Advantages of using:

- **Task Management:** Create tasks, assign color-coded priorities and deadlines, and track due dates visually.
- **Flexibility:** Easily customize boards, columns, icons, and backgrounds to fit any workflow.
- **Personalization:** Switch seamlessly between `Light`, `Dark`, and `Violet` themes.
- **Intuitive Design:** Clean, responsive interface with smooth drag-and-drop task organization.

## Technologies used:

1. **Programming languages:**
   - `JavaScript (ES6+)`

2. **Frameworks and Libraries:**
   - `React 18`
   - `Redux Toolkit` & `redux-persist`
   - `React Router DOM v6`
   - `Formik` & `Yup`
   - `react-beautiful-dnd` (drag-and-drop)
   - `@react-oauth/google` (Google authorization)
   - `Material UI` (`@mui/material`, `@mui/x-date-pickers`) & `Styled Components`
   - `React DatePicker`, `React Toastify`, `React Loader Spinner`, `React Ellipsis Text`

3. **API & Utilities:**
   - `Axios` (REST API integration)
   - `Day.js`
   - `Cloudinary` (board backgrounds & user avatars)

4. **Build Tools & Development:**
   - `Vite`
   - `ESLint`
   - `Postman`
   - `Git` & `GitHub`
   - `Vercel`

---

**Task Pro** is a well-designed and powerful task management application with rich functionality for organizing personal and team workflows. Thanks to its flexible board customization, 3 color themes, drag-and-drop interaction, and `Google` authorization, it delivers a fast and convenient experience across all devices.
