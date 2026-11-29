# Travel Planner: Complete Project Code

Create the folder structure below, then copy each file's code into the path shown in its heading.

## Setup

```bash
# Terminal 1 (backend)
cd travel-planner/server
cp .env.example .env   # fill in MONGO_URI, GOOGLE_PLACES_KEY, GEMINI_API_KEY
npm install
npm run dev

# Terminal 2 (frontend)
cd travel-planner/client
cp .env.example .env   # fill in VITE_GOOGLE_MAPS_KEY
npm install
npm run dev
```

Open http://localhost:5173

## Folder structure

```
travel-planner/server/.env.example
travel-planner/server/middleware/upload.js
travel-planner/server/models/Trip.js
travel-planner/server/package.json
travel-planner/server/routes/chat.js
travel-planner/server/routes/docs.js
travel-planner/server/routes/places.js
travel-planner/server/routes/trips.js
travel-planner/server/seed.js
travel-planner/server/server.js
travel-planner/server/utils/gemini.js
travel-planner/server/utils/places.js
travel-planner/.gitignore
travel-planner/client/.env.example
travel-planner/client/index.html
travel-planner/client/package.json
travel-planner/client/postcss.config.js
travel-planner/client/src/App.jsx
travel-planner/client/src/api/axios.js
travel-planner/client/src/components/BudgetBar.jsx
travel-planner/client/src/components/ChatWidget.jsx
travel-planner/client/src/components/DestinationCards.jsx
travel-planner/client/src/components/DocsPanel.jsx
travel-planner/client/src/components/MapView.jsx
travel-planner/client/src/components/Timeline.jsx
travel-planner/client/src/components/TripSetup.jsx
travel-planner/client/src/context/TripContext.jsx
travel-planner/client/src/index.css
travel-planner/client/src/main.jsx
travel-planner/client/tailwind.config.js
travel-planner/client/vite.config.js
travel-planner/server/uploads/   (empty folder, create it)
```


---

## `server/.env.example`

```
PORT=5000
MONGO_URI=mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/travel-planner
GOOGLE_PLACES_KEY=your_server_side_places_key
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=gemini-2.0-flash
```


---

## `server/middleware/upload.js`

```js
import multer from 'multer';
import path from 'path';
import { fileURLToPath } from 'url';

const dir = path.join(path.dirname(fileURLToPath(import.meta.url)), '..', 'uploads');

export default multer({
  storage: multer.diskStorage({
    destination: dir,
    filename: (req, file, cb) => cb(null, Date.now() + '-' + file.originalname.replace(/[^\w.\-]/g, '_')),
  }),
  limits: { fileSize: 10 * 1024 * 1024 },
});
```


---

## `server/models/Trip.js`

```js
import mongoose from 'mongoose';

const activitySchema = new mongoose.Schema({
  placeId: String,
  name: { type: String, required: true },
  address: String,
  lat: Number,
  lng: Number,
  rating: Number,
  startTime: { type: String, default: '09:00' },
  notes: { type: String, default: '' },
  estimatedCost: { type: Number, default: 0, min: 0 },
  actualCost: { type: Number, default: 0, min: 0 },
});

const daySchema = new mongoose.Schema({
  date: Date,
  activities: [activitySchema],
});

const docSchema = new mongoose.Schema({
  name: String,
  url: String,
  type: String,
  uploadedAt: { type: Date, default: Date.now },
});

const tripSchema = new mongoose.Schema({
  title: { type: String, required: true },
  destination: String,
  startDate: Date,
  endDate: Date,
  totalBudget: { type: Number, default: 0 },
  totalEstimated: { type: Number, default: 0 },
  totalActual: { type: Number, default: 0 },
  days: [daySchema],
  documents: [docSchema],
}, { timestamps: true });

// Budget vs Actual: recalculated automatically on every save
tripSchema.pre('save', function (next) {
  let est = 0, act = 0;
  for (const day of this.days) {
    day.activities.sort((a, b) => (a.startTime || '').localeCompare(b.startTime || ''));
    for (const a of day.activities) { est += a.estimatedCost || 0; act += a.actualCost || 0; }
  }
  this.totalEstimated = est;
  this.totalActual = act;
  next();
});

export default mongoose.model('Trip', tripSchema);
```


---

## `server/package.json`

```json
{
  "name": "travel-planner-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": { "dev": "nodemon server.js", "start": "node server.js", "seed": "node seed.js" },
  "dependencies": {
    "cors": "^2.8.5", "dotenv": "^16.4.5", "express": "^4.19.2",
    "mongoose": "^8.4.0", "multer": "^1.4.5-lts.1"
  },
  "devDependencies": { "nodemon": "^3.1.0" }
}
```


---

## `server/routes/chat.js`

```js
import { Router } from 'express';
import Trip from '../models/Trip.js';
import { askGemini } from '../utils/gemini.js';
import { searchPlaces } from '../utils/places.js';

const router = Router();

// Feature 1: AI Itinerary Generator
router.post('/suggest', async (req, res, next) => {
  try {
    const { tripId, prompt } = req.body;
    const trip = await Trip.findById(tripId);
    if (!trip) return res.status(404).json({ error: 'Trip not found' });

    const instruction = `You are a travel planner. Return ONLY JSON of the form
{"days":[{"day":1,"activities":[{"name":"Place name","time":"09:00","estimatedCost":500,"notes":"short tip"}]}]}
for a ${trip.days.length}-day trip to ${trip.destination || trip.title}. Costs are in INR. Use real, specific places, 3-5 activities per day.
User request: ${prompt}`;

    const plan = JSON.parse(await askGemini(instruction, true));
    for (const d of plan.days || []) {
      const day = trip.days[d.day - 1];
      if (!day) continue;
      for (const a of d.activities || []) {
        const [place] = await searchPlaces(`${a.name} ${trip.destination || ''}`).catch(() => []);
        day.activities.push({
          name: place?.name || a.name,
          placeId: place?.placeId,
          address: place?.address,
          lat: place?.lat,
          lng: place?.lng,
          rating: place?.rating,
          startTime: a.time || '09:00',
          estimatedCost: Number(a.estimatedCost) || 0,
          notes: a.notes || '',
        });
      }
    }
    await trip.save();
    res.json(trip);
  } catch (e) { next(e); }
});

// Feature 2: Context-aware Trip Assistant
router.post('/assistant', async (req, res, next) => {
  try {
    const { tripId, message } = req.body;
    const trip = await Trip.findById(tripId);
    if (!trip) return res.status(404).json({ error: 'Trip not found' });

    const context = JSON.stringify({
      title: trip.title, destination: trip.destination,
      budget: trip.totalBudget, estimated: trip.totalEstimated, actual: trip.totalActual,
      days: trip.days.map((d, i) => ({
        day: i + 1,
        activities: d.activities.map((a) => ({ name: a.name, time: a.startTime, est: a.estimatedCost, actual: a.actualCost })),
      })),
    });
    const reply = await askGemini(
      `You are a concise travel assistant. Currency is INR. Use this trip data to answer.\nTRIP: ${context}\nUSER: ${message}`
    );
    res.json({ reply });
  } catch (e) { next(e); }
});

export default router;
```


---

## `server/routes/docs.js`

```js
import { Router } from 'express';
import fs from 'fs';
import path from 'path';
import { fileURLToPath } from 'url';
import Trip from '../models/Trip.js';
import upload from '../middleware/upload.js';

const router = Router();
const uploadDir = path.join(path.dirname(fileURLToPath(import.meta.url)), '..', 'uploads');

router.post('/:id/documents', upload.single('file'), async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    if (!trip || !req.file) return res.status(400).json({ error: 'Trip or file missing' });
    trip.documents.push({
      name: req.file.originalname,
      url: '/uploads/' + req.file.filename,
      type: req.file.mimetype,
    });
    await trip.save();
    res.status(201).json(trip);
  } catch (e) { next(e); }
});

router.delete('/:id/documents/:docId', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    const doc = trip?.documents.id(req.params.docId);
    if (!doc) return res.status(404).json({ error: 'Document not found' });
    fs.unlink(path.join(uploadDir, path.basename(doc.url)), () => {});
    trip.documents.pull(req.params.docId);
    await trip.save();
    res.json(trip);
  } catch (e) { next(e); }
});

export default router;
```


---

## `server/routes/places.js`

```js
import { Router } from 'express';
import { searchPlaces } from '../utils/places.js';

const router = Router();

router.get('/search', async (req, res, next) => {
  try {
    if (!req.query.q) return res.json([]);
    res.json(await searchPlaces(req.query.q));
  } catch (e) { next(e); }
});

export default router;
```


---

## `server/routes/trips.js`

```js
import { Router } from 'express';
import Trip from '../models/Trip.js';

const router = Router();

function buildDays(start, end) {
  const days = [];
  const d = new Date(start);
  const last = new Date(end);
  while (d <= last && days.length < 30) {
    days.push({ date: new Date(d), activities: [] });
    d.setDate(d.getDate() + 1);
  }
  return days;
}

function findActivity(trip, actId) {
  for (const day of trip.days) {
    const act = day.activities.id(actId);
    if (act) return { day, act };
  }
  return null;
}

// Create trip
router.post('/', async (req, res, next) => {
  try {
    const { title, destination, startDate, endDate, totalBudget } = req.body;
    const trip = await Trip.create({
      title, destination, startDate, endDate,
      totalBudget: Number(totalBudget) || 0,
      days: buildDays(startDate, endDate),
    });
    res.status(201).json(trip);
  } catch (e) { next(e); }
});

// Get trip
router.get('/:id', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    if (!trip) return res.status(404).json({ error: 'Trip not found' });
    res.json(trip);
  } catch (e) { next(e); }
});

// Update trip-level fields (e.g. total budget)
router.put('/:id', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    if (!trip) return res.status(404).json({ error: 'Trip not found' });
    for (const k of ['title', 'destination', 'totalBudget']) if (k in req.body) trip[k] = req.body[k];
    await trip.save();
    res.json(trip);
  } catch (e) { next(e); }
});

// Add activity to a day
router.post('/:id/days/:dayId/activities', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    const day = trip?.days.id(req.params.dayId);
    if (!day) return res.status(404).json({ error: 'Day not found' });
    day.activities.push(req.body);
    await trip.save();
    res.status(201).json(trip);
  } catch (e) { next(e); }
});

// Edit activity (notes, costs, time)
router.put('/:id/activities/:actId', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    const found = trip && findActivity(trip, req.params.actId);
    if (!found) return res.status(404).json({ error: 'Activity not found' });
    for (const k of ['notes', 'startTime', 'estimatedCost', 'actualCost', 'name']) {
      if (k in req.body) found.act[k] = req.body[k];
    }
    await trip.save();
    res.json(trip);
  } catch (e) { next(e); }
});

// Delete activity
router.delete('/:id/activities/:actId', async (req, res, next) => {
  try {
    const trip = await Trip.findById(req.params.id);
    const found = trip && findActivity(trip, req.params.actId);
    if (!found) return res.status(404).json({ error: 'Activity not found' });
    found.day.activities.pull(req.params.actId);
    await trip.save();
    res.json(trip);
  } catch (e) { next(e); }
});

export default router;
```


---

## `server/seed.js`

```js
import 'dotenv/config';
import mongoose from 'mongoose';
import Trip from './models/Trip.js';

await mongoose.connect(process.env.MONGO_URI);
const trip = await Trip.create({
  title: 'Jaipur Heritage Weekend', destination: 'Jaipur, India',
  startDate: '2026-12-12', endDate: '2026-12-14', totalBudget: 25000,
  days: [
    { date: '2026-12-12', activities: [
      { name: 'Amber Fort', address: 'Devisinghpura, Amer, Jaipur', lat: 26.9855, lng: 75.8513, rating: 4.6, startTime: '09:00', estimatedCost: 1500, notes: 'Go early to avoid crowds' },
      { name: 'Laxmi Misthan Bhandar', address: 'Johari Bazar, Jaipur', lat: 26.9196, lng: 75.8264, rating: 4.3, startTime: '13:00', estimatedCost: 800, notes: 'Try ghewar' },
    ] },
    { date: '2026-12-13', activities: [
      { name: 'City Palace', address: 'Tripolia Bazar, Jaipur', lat: 26.9258, lng: 75.8237, rating: 4.5, startTime: '10:00', estimatedCost: 2000, notes: '' },
      { name: 'Hawa Mahal', address: 'Hawa Mahal Rd, Jaipur', lat: 26.9239, lng: 75.8267, rating: 4.4, startTime: '15:00', estimatedCost: 500, notes: '' },
    ] },
    { date: '2026-12-14', activities: [] },
  ],
});
console.log('Seeded trip id:', trip._id.toString());
process.exit(0);
```


---

## `server/server.js`

```js
import 'dotenv/config';
import express from 'express';
import cors from 'cors';
import mongoose from 'mongoose';
import path from 'path';
import { fileURLToPath } from 'url';
import tripRoutes from './routes/trips.js';
import placeRoutes from './routes/places.js';
import chatRoutes from './routes/chat.js';
import docRoutes from './routes/docs.js';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const app = express();
app.use(cors());
app.use(express.json());
app.use('/uploads', express.static(path.join(__dirname, 'uploads')));

app.use('/api/trips', tripRoutes);
app.use('/api/trips', docRoutes);
app.use('/api/places', placeRoutes);
app.use('/api/chat', chatRoutes);

app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: err.message || 'Server error' });
});

mongoose.connect(process.env.MONGO_URI).then(() => {
  console.log('MongoDB connected');
  app.listen(process.env.PORT || 5000, () => console.log('API on port ' + (process.env.PORT || 5000)));
}).catch((e) => { console.error('Mongo connection failed', e.message); process.exit(1); });
```


---

## `server/utils/gemini.js`

```js
export async function askGemini(prompt, json = false) {
  const model = process.env.GEMINI_MODEL || 'gemini-2.0-flash';
  const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${process.env.GEMINI_API_KEY}`;
  const r = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      contents: [{ parts: [{ text: prompt }] }],
      generationConfig: json ? { responseMimeType: 'application/json' } : {},
    }),
  });
  if (!r.ok) throw new Error('Gemini error: ' + (await r.text()));
  const data = await r.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text || '';
}
```


---

## `server/utils/places.js`

```js
const cache = new Map();

export async function searchPlaces(q) {
  const key = q.toLowerCase().trim();
  if (cache.has(key)) return cache.get(key);
  const r = await fetch('https://places.googleapis.com/v1/places:searchText', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Goog-Api-Key': process.env.GOOGLE_PLACES_KEY,
      'X-Goog-FieldMask': 'places.id,places.displayName,places.formattedAddress,places.location,places.rating',
    },
    body: JSON.stringify({ textQuery: q, maxResultCount: 6 }),
  });
  if (!r.ok) throw new Error('Places API error: ' + (await r.text()));
  const data = await r.json();
  const results = (data.places || []).map((p) => ({
    placeId: p.id,
    name: p.displayName?.text,
    address: p.formattedAddress,
    lat: p.location?.latitude,
    lng: p.location?.longitude,
    rating: p.rating,
  }));
  cache.set(key, results);
  return results;
}
```


---

## `.gitignore`

```
node_modules
.env
server/uploads/*
!server/uploads/.gitkeep
```


---

## `client/.env.example`

```
VITE_GOOGLE_MAPS_KEY=your_maps_javascript_key
```


---

## `client/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Travel Planner</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```


---

## `client/package.json`

```json
{
  "name": "travel-planner-client",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview" },
  "dependencies": {
    "@react-google-maps/api": "^2.19.3", "axios": "^1.7.2",
    "react": "^18.3.1", "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1", "autoprefixer": "^10.4.19",
    "postcss": "^8.4.38", "tailwindcss": "^3.4.4", "vite": "^5.3.1"
  }
}
```


---

## `client/postcss.config.js`

```js
export default { plugins: { tailwindcss: {}, autoprefixer: {} } };
```


---

## `client/src/App.jsx`

```jsx
import { useState } from 'react';
import { useTrip } from './context/TripContext';
import TripSetup from './components/TripSetup';
import BudgetBar from './components/BudgetBar';
import Timeline from './components/Timeline';
import MapView from './components/MapView';
import DestinationCards from './components/DestinationCards';
import DocsPanel from './components/DocsPanel';
import ChatWidget from './components/ChatWidget';

export default function App() {
  const { trip, loading, resetTrip } = useTrip();
  const [tab, setTab] = useState('plan');

  if (loading) return <p className="p-8">Loading...</p>;
  if (!trip) return <TripSetup />;

  return (
    <div className="min-h-screen">
      <header className="sticky top-0 z-20 bg-white border-b shadow-sm">
        <div className="max-w-7xl mx-auto px-4 py-3 space-y-2">
          <div className="flex items-center justify-between">
            <h1 className="text-xl font-bold">{trip.title}</h1>
            <div className="flex gap-2 text-sm">
              {['plan', 'documents'].map((t) => (
                <button key={t} onClick={() => setTab(t)}
                  className={`px-3 py-1 rounded-full capitalize ${tab === t ? 'bg-indigo-600 text-white' : 'bg-slate-100'}`}>{t}</button>
              ))}
              <button onClick={resetTrip} className="px-3 py-1 rounded-full bg-slate-100">New trip</button>
            </div>
          </div>
          <BudgetBar />
        </div>
      </header>

      <main className="max-w-7xl mx-auto p-4">
        {tab === 'plan' ? (
          <div className="grid lg:grid-cols-2 gap-4">
            <div className="space-y-4">
              <DestinationCards />
              <Timeline />
            </div>
            <div className="lg:sticky lg:top-32 h-[70vh]"><MapView /></div>
          </div>
        ) : <DocsPanel />}
      </main>
      <ChatWidget />
    </div>
  );
}
```


---

## `client/src/api/axios.js`

```js
import axios from 'axios';
export default axios.create({ baseURL: '/api' });
```


---

## `client/src/components/BudgetBar.jsx`

```jsx
import { useTrip } from '../context/TripContext';

const fmt = (n) => '₹' + Math.round(n || 0).toLocaleString('en-IN');

export default function BudgetBar() {
  const { trip } = useTrip();
  const { totalBudget, totalEstimated, totalActual } = trip;
  const pct = totalBudget ? (totalEstimated / totalBudget) * 100 : 0;
  const color = pct > 100 ? 'bg-red-500' : pct >= 80 ? 'bg-yellow-400' : 'bg-green-500';

  return (
    <div>
      <div className="h-3 bg-slate-200 rounded-full overflow-hidden">
        <div className={`h-full transition-all duration-500 ${color}`} style={{ width: `${Math.min(pct, 100)}%` }} />
      </div>
      <div className="flex flex-wrap justify-between text-xs mt-1 text-slate-600">
        <span>Estimated {fmt(totalEstimated)} / Budget {fmt(totalBudget)} ({pct.toFixed(0)}%)</span>
        <span>Actual {fmt(totalActual)}</span>
        {pct > 100 && <span className="text-red-600 font-semibold">Over budget by {fmt(totalEstimated - totalBudget)}</span>}
      </div>
    </div>
  );
}
```


---

## `client/src/components/ChatWidget.jsx`

```jsx
import { useState } from 'react';
import { useTrip } from '../context/TripContext';

export default function ChatWidget() {
  const { askAssistant, generateItinerary } = useTrip();
  const [open, setOpen] = useState(false);
  const [mode, setMode] = useState('assistant'); // 'assistant' | 'generate'
  const [input, setInput] = useState('');
  const [msgs, setMsgs] = useState([{ role: 'bot', text: 'Hi! Ask about your trip, or switch to "generate" to auto-build an itinerary.' }]);
  const [busy, setBusy] = useState(false);

  const send = async (e) => {
    e.preventDefault();
    if (!input.trim() || busy) return;
    const text = input;
    setInput('');
    setMsgs((m) => [...m, { role: 'user', text }]);
    setBusy(true);
    try {
      if (mode === 'generate') {
        await generateItinerary(text);
        setMsgs((m) => [...m, { role: 'bot', text: 'Itinerary added to your timeline and map. Budget bar updated.' }]);
      } else {
        const reply = await askAssistant(text);
        setMsgs((m) => [...m, { role: 'bot', text: reply }]);
      }
    } catch {
      setMsgs((m) => [...m, { role: 'bot', text: 'Something went wrong. Please try again.' }]);
    } finally { setBusy(false); }
  };

  if (!open) return (
    <button onClick={() => setOpen(true)} className="fixed bottom-5 right-5 bg-indigo-600 text-white rounded-full w-14 h-14 shadow-lg text-2xl">💬</button>
  );

  return (
    <div className="fixed bottom-5 right-5 w-80 h-[28rem] bg-white rounded-2xl shadow-2xl flex flex-col z-30">
      <div className="flex items-center justify-between p-3 border-b">
        <div className="flex gap-1 text-xs">
          {['assistant', 'generate'].map((m) => (
            <button key={m} onClick={() => setMode(m)}
              className={`px-2 py-1 rounded-full capitalize ${mode === m ? 'bg-indigo-600 text-white' : 'bg-slate-100'}`}>{m}</button>
          ))}
        </div>
        <button onClick={() => setOpen(false)}>✕</button>
      </div>
      <div className="flex-1 overflow-y-auto p-3 space-y-2 text-sm">
        {msgs.map((m, i) => (
          <div key={i} className={`max-w-[85%] rounded-xl px-3 py-2 whitespace-pre-wrap ${m.role === 'user' ? 'bg-indigo-600 text-white ml-auto' : 'bg-slate-100'}`}>{m.text}</div>
        ))}
        {busy && <div className="text-slate-400 text-xs">Thinking...</div>}
      </div>
      <form onSubmit={send} className="p-2 border-t flex gap-2">
        <input value={input} onChange={(e) => setInput(e.target.value)}
          placeholder={mode === 'generate' ? 'e.g. food and heritage, budget friendly' : 'Am I over budget?'}
          className="flex-1 border rounded-lg px-2 py-1 text-sm" />
        <button className="bg-indigo-600 text-white rounded-lg px-3 text-sm">Send</button>
      </form>
    </div>
  );
}
```


---

## `client/src/components/DestinationCards.jsx`

```jsx
import { useState } from 'react';
import { useTrip } from '../context/TripContext';

function PlaceCard({ place }) {
  const { trip, addActivity, setSelected, setSearchResults } = useTrip();
  const [notes, setNotes] = useState('');
  const [dayId, setDayId] = useState(trip.days[0]?._id);

  const add = async () => {
    await addActivity(dayId, { ...place, notes });
    setSearchResults([]);
  };

  return (
    <div className="bg-white rounded-xl shadow-sm p-3 space-y-2 min-w-[250px]">
      <button onClick={() => setSelected(place)} className="font-semibold text-left hover:text-indigo-600">{place.name}</button>
      <p className="text-xs text-slate-500">{place.address}</p>
      <p className="text-sm">{place.rating ? `⭐ ${place.rating}` : 'No rating'}</p>
      <textarea value={notes} onChange={(e) => setNotes(e.target.value)} placeholder="Add a note..." rows={2}
        className="w-full border rounded px-2 py-1 text-sm" />
      <div className="flex gap-2">
        <select value={dayId} onChange={(e) => setDayId(e.target.value)} className="border rounded px-2 py-1 text-sm flex-1">
          {trip.days.map((d, i) => <option key={d._id} value={d._id}>Day {i + 1}</option>)}
        </select>
        <button onClick={add} className="bg-indigo-600 text-white rounded px-3 py-1 text-sm">Add</button>
      </div>
    </div>
  );
}

export default function DestinationCards() {
  const { trip, searchPlaces, searchResults } = useTrip();
  const [q, setQ] = useState('');
  const [busy, setBusy] = useState(false);

  const submit = async (e) => {
    e.preventDefault();
    setBusy(true);
    try { await searchPlaces(`${q} ${trip.destination || ''}`); } finally { setBusy(false); }
  };

  return (
    <section>
      <form onSubmit={submit} className="flex gap-2">
        <input value={q} onChange={(e) => setQ(e.target.value)} placeholder={`Search places in ${trip.destination || 'your destination'}...`}
          className="flex-1 border rounded-lg px-3 py-2 bg-white" />
        <button className="bg-indigo-600 text-white rounded-lg px-4">{busy ? '...' : 'Search'}</button>
      </form>
      {searchResults.length > 0 && (
        <div className="flex gap-3 overflow-x-auto py-3">
          {searchResults.map((p) => <PlaceCard key={p.placeId} place={p} />)}
        </div>
      )}
    </section>
  );
}
```


---

## `client/src/components/DocsPanel.jsx`

```jsx
import { useState } from 'react';
import { useTrip } from '../context/TripContext';

export default function DocsPanel() {
  const { trip, uploadDoc, deleteDoc } = useTrip();
  const [drag, setDrag] = useState(false);
  const [busy, setBusy] = useState(false);

  const handle = async (files) => {
    setBusy(true);
    try { for (const f of files) await uploadDoc(f); } finally { setBusy(false); }
  };

  return (
    <section className="max-w-2xl mx-auto space-y-4">
      <div
        onDragOver={(e) => { e.preventDefault(); setDrag(true); }}
        onDragLeave={() => setDrag(false)}
        onDrop={(e) => { e.preventDefault(); setDrag(false); handle(e.dataTransfer.files); }}
        className={`border-2 border-dashed rounded-2xl p-10 text-center ${drag ? 'border-indigo-500 bg-indigo-50' : 'border-slate-300 bg-white'}`}
      >
        <p className="mb-2">{busy ? 'Uploading...' : 'Drag and drop tickets, bookings, IDs here'}</p>
        <input type="file" multiple onChange={(e) => handle(e.target.files)} />
      </div>
      <ul className="space-y-2">
        {trip.documents.length === 0 && <li className="text-sm text-slate-400">No documents yet.</li>}
        {trip.documents.map((d) => (
          <li key={d._id} className="bg-white rounded-xl p-3 flex justify-between items-center shadow-sm">
            <a href={d.url} target="_blank" rel="noreferrer" className="text-indigo-600 hover:underline truncate">{d.name}</a>
            <button onClick={() => deleteDoc(d._id)} className="text-red-500 text-xs">Delete</button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```


---

## `client/src/components/MapView.jsx`

```jsx
import { useEffect, useMemo, useRef } from 'react';
import { GoogleMap, Marker, InfoWindow, useJsApiLoader } from '@react-google-maps/api';
import { useTrip } from '../context/TripContext';

export default function MapView() {
  const { trip, searchResults, selected, setSelected } = useTrip();
  const mapRef = useRef(null);
  const { isLoaded, loadError } = useJsApiLoader({ googleMapsApiKey: import.meta.env.VITE_GOOGLE_MAPS_KEY });

  const activities = useMemo(
    () => trip.days.flatMap((d, i) => d.activities.filter((a) => a.lat != null).map((a) => ({ ...a, day: i + 1 }))),
    [trip]
  );

  useEffect(() => {
    if (!mapRef.current) return;
    if (selected?.lat != null) {
      mapRef.current.panTo({ lat: selected.lat, lng: selected.lng });
      mapRef.current.setZoom(15);
    } else if (activities.length || searchResults.length) {
      const b = new window.google.maps.LatLngBounds();
      [...activities, ...searchResults].forEach((p) => p.lat != null && b.extend({ lat: p.lat, lng: p.lng }));
      mapRef.current.fitBounds(b, 60);
    }
  }, [selected, activities, searchResults]);

  if (loadError) return <div className="p-4 bg-red-50 rounded-xl">Map failed to load. Check VITE_GOOGLE_MAPS_KEY.</div>;
  if (!isLoaded) return <div className="h-full bg-slate-200 rounded-xl animate-pulse" />;

  return (
    <GoogleMap
      mapContainerClassName="w-full h-full rounded-xl"
      center={{ lat: 26.9124, lng: 75.7873 }}
      zoom={5}
      onLoad={(m) => (mapRef.current = m)}
    >
      {activities.map((a) => (
        <Marker key={a._id} position={{ lat: a.lat, lng: a.lng }} label={String(a.day)} onClick={() => setSelected(a)} />
      ))}
      {searchResults.map((p) => (
        <Marker key={p.placeId} position={{ lat: p.lat, lng: p.lng }} opacity={0.6} onClick={() => setSelected(p)} />
      ))}
      {selected?.lat != null && (
        <InfoWindow position={{ lat: selected.lat, lng: selected.lng }} onCloseClick={() => setSelected(null)}>
          <div className="text-sm">
            <b>{selected.name}</b>
            {selected.rating && <div>⭐ {selected.rating}</div>}
          </div>
        </InfoWindow>
      )}
    </GoogleMap>
  );
}
```


---

## `client/src/components/Timeline.jsx`

```jsx
import { useTrip } from '../context/TripContext';

function ActivityRow({ act }) {
  const { updateActivity, removeActivity, setSelected, selected } = useTrip();
  const save = (field) => (e) => {
    const v = field === 'notes' || field === 'startTime' ? e.target.value : Number(e.target.value) || 0;
    if (v !== act[field]) updateActivity(act._id, { [field]: v });
  };
  const num = 'w-24 border rounded px-2 py-1 text-sm';
  const active = selected?._id === act._id;

  return (
    <div className={`relative pl-6 pb-4 border-l-2 ${active ? 'border-indigo-500' : 'border-slate-200'}`}>
      <span className="absolute -left-[7px] top-1 w-3 h-3 rounded-full bg-indigo-500" />
      <div className="bg-white rounded-xl shadow-sm p-3 space-y-2">
        <div className="flex items-center justify-between gap-2">
          <button onClick={() => setSelected(act)} className="font-semibold text-left hover:text-indigo-600">{act.name}</button>
          <input type="time" defaultValue={act.startTime} onBlur={save('startTime')} className="border rounded px-2 py-1 text-sm" />
        </div>
        <textarea defaultValue={act.notes} onBlur={save('notes')} placeholder="Notes..." rows={1}
          className="w-full border rounded px-2 py-1 text-sm" />
        <div className="flex flex-wrap items-center gap-3 text-sm">
          <label>Est ₹ <input type="number" min="0" defaultValue={act.estimatedCost} onBlur={save('estimatedCost')} className={num} /></label>
          <label>Actual ₹ <input type="number" min="0" defaultValue={act.actualCost} onBlur={save('actualCost')} className={num} /></label>
          <button onClick={() => removeActivity(act._id)} className="ml-auto text-red-500 text-xs">Remove</button>
        </div>
      </div>
    </div>
  );
}

export default function Timeline() {
  const { trip } = useTrip();
  return (
    <section>
      <h2 className="text-lg font-bold mb-3">Itinerary</h2>
      {trip.days.map((day, i) => (
        <div key={day._id} className="mb-6">
          <h3 className="font-semibold text-indigo-700 mb-2">
            Day {i + 1} · {new Date(day.date).toLocaleDateString('en-IN', { weekday: 'short', day: 'numeric', month: 'short' })}
          </h3>
          {day.activities.length === 0 && <p className="text-sm text-slate-400 pl-6">Nothing planned yet. Search a place above to add one.</p>}
          {day.activities.map((a) => <ActivityRow key={a._id} act={a} />)}
        </div>
      ))}
    </section>
  );
}
```


---

## `client/src/components/TripSetup.jsx`

```jsx
import { useState } from 'react';
import { useTrip } from '../context/TripContext';

export default function TripSetup() {
  const { createTrip } = useTrip();
  const [f, setF] = useState({ title: '', destination: '', startDate: '', endDate: '', totalBudget: '' });
  const set = (k) => (e) => setF({ ...f, [k]: e.target.value });

  const submit = (e) => { e.preventDefault(); createTrip(f); };
  const input = 'w-full border rounded-lg px-3 py-2';

  return (
    <div className="min-h-screen grid place-items-center p-4">
      <form onSubmit={submit} className="bg-white p-6 rounded-2xl shadow w-full max-w-md space-y-3">
        <h1 className="text-2xl font-bold">Plan a new trip</h1>
        <input required placeholder="Trip title" className={input} value={f.title} onChange={set('title')} />
        <input required placeholder="Destination (e.g. Jaipur)" className={input} value={f.destination} onChange={set('destination')} />
        <div className="flex gap-2">
          <input required type="date" className={input} value={f.startDate} onChange={set('startDate')} />
          <input required type="date" className={input} value={f.endDate} onChange={set('endDate')} />
        </div>
        <input required type="number" min="0" placeholder="Total budget (₹)" className={input} value={f.totalBudget} onChange={set('totalBudget')} />
        <button className="w-full bg-indigo-600 text-white rounded-lg py-2 font-medium">Create trip</button>
      </form>
    </div>
  );
}
```


---

## `client/src/context/TripContext.jsx`

```jsx
import { createContext, useContext, useEffect, useState } from 'react';
import api from '../api/axios';

const Ctx = createContext();
export const useTrip = () => useContext(Ctx);

export function TripProvider({ children }) {
  const [trip, setTrip] = useState(null);
  const [loading, setLoading] = useState(true);
  const [selected, setSelected] = useState(null);       // activity or place focused on the map
  const [searchResults, setSearchResults] = useState([]);

  useEffect(() => {
    const id = localStorage.getItem('tripId');
    if (!id) return setLoading(false);
    api.get(`/trips/${id}`)
      .then((r) => setTrip(r.data))
      .catch(() => localStorage.removeItem('tripId'))
      .finally(() => setLoading(false));
  }, []);

  // Every mutation returns the full trip with backend-calculated totals
  const apply = (r) => { setTrip(r.data); return r.data; };

  const createTrip = async (data) => {
    const r = await api.post('/trips', data);
    localStorage.setItem('tripId', r.data._id);
    apply(r);
  };
  const addActivity = (dayId, place) => api.post(`/trips/${trip._id}/days/${dayId}/activities`, place).then(apply);
  const updateActivity = (actId, patch) => api.put(`/trips/${trip._id}/activities/${actId}`, patch).then(apply);
  const removeActivity = (actId) => api.delete(`/trips/${trip._id}/activities/${actId}`).then(apply);
  const updateTrip = (patch) => api.put(`/trips/${trip._id}`, patch).then(apply);
  const uploadDoc = (file) => {
    const fd = new FormData();
    fd.append('file', file);
    return api.post(`/trips/${trip._id}/documents`, fd).then(apply);
  };
  const deleteDoc = (docId) => api.delete(`/trips/${trip._id}/documents/${docId}`).then(apply);
  const searchPlaces = async (q) => {
    const r = await api.get('/places/search', { params: { q } });
    setSearchResults(r.data);
  };
  const generateItinerary = (prompt) => api.post('/chat/suggest', { tripId: trip._id, prompt }).then(apply);
  const askAssistant = (message) => api.post('/chat/assistant', { tripId: trip._id, message }).then((r) => r.data.reply);
  const resetTrip = () => { localStorage.removeItem('tripId'); setTrip(null); };

  return (
    <Ctx.Provider value={{
      trip, loading, selected, setSelected, searchResults, setSearchResults,
      createTrip, addActivity, updateActivity, removeActivity, updateTrip,
      uploadDoc, deleteDoc, searchPlaces, generateItinerary, askAssistant, resetTrip,
    }}>
      {children}
    </Ctx.Provider>
  );
}
```


---

## `client/src/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
body { @apply bg-slate-50 text-slate-800; }
```


---

## `client/src/main.jsx`

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import { TripProvider } from './context/TripContext.jsx';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <TripProvider><App /></TripProvider>
);
```


---

## `client/tailwind.config.js`

```js
export default { content: ['./index.html', './src/**/*.{js,jsx}'], theme: { extend: {} }, plugins: [] };
```


---

## `client/vite.config.js`

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': 'http://localhost:5000',
      '/uploads': 'http://localhost:5000',
    },
  },
});
```
