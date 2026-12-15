# Donatella

A live talent-and-brand marketplace for the Saudi market, connecting brands with talent through browsing, hiring workflows, and realtime updates in Arabic and English.

**Live:** https://donatella.sa/

## My role

I was the main frontend contributor in a team of three, building the marketplace interface and the client-side flows brands and talent use day to day.

## Stack

- React 18 with Vite and React Router
- Tailwind CSS, Framer Motion, Swiper, and Lucide icons
- Zustand for client state and TanStack Query for server state
- Axios for API requests and Socket.IO client for realtime updates
- i18next / react-i18next for Arabic/English internationalization
- React Hook Form with Zod validation, React Toastify, and country/state/city data helpers

## Key features

- Talent browsing and discovery for brands
- Hiring workflows between brands and talent
- Realtime updates over Socket.IO
- Arabic/English interface with i18n support
- Form-heavy flows with schema validation
- Responsive, animated marketing and marketplace screens

## Technical highlights

- Separating server state (TanStack Query) from UI/client state (Zustand) so marketplace data stays fresh without tangling it into global stores.
- Handling Arabic and English in one codebase, including the layout and copy changes that come with switching languages.
- Wiring realtime Socket.IO updates into a React UI alongside regular REST data fetched with Axios.
- Keeping large, form-driven hiring flows manageable with React Hook Form and Zod schemas.

## Local setup

```bash
git clone https://github.com/Emshaty68/Donatella.git
cd Donatella
npm install
```

Create a local `.env` file if your environment needs API endpoints configured (placeholders only — never commit real values):

```bash
VITE_API_BASE_URL=https://your-api.example.com
```

Run the app:

```bash
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build    # production build
npm run preview  # preview the production build
npm run lint     # run ESLint
```
