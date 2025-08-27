# greenhouse-simulator
git init
git branch -M main
git remote add origin https://github.com/Tama-teach/greenhouse-sim.git

git add .
git commit -m "Initial commit - Greenhouse Effect Simulation"

git push -u origin main

npm install gh-pages --save-dev
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "deploy": "gh-pages -d dist"
}
"homepage": "https://Tama-teach.github.io/greenhouse-sim"
npm run build
npm run deploy


import React, { useMemo, useState, useEffect, useRef } from "react";
import { ComposableMap, Geographies, Geography, Marker } from "react-simple-maps";
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Legend } from "recharts";
import { Play, Square, RefreshCcw, ThermometerSun, Globe2, CloudRainWind, FlameKindling, Waves } from "lucide-react";

// TopoJSON world map (lightweight)
const geoUrl = "https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json";

// Utility: color scale from cool (blue) to hot (red) for deltaT (0–6°C+)
function tempToColorCooled(t) {
  // Clamp 0..6
  const x = Math.max(0, Math.min(6, t));
  // Interpolate hue: 220 (blue) -> 0 (red)
  const hue = 220 - (220 * x) / 6;
  const sat = 85; // %
  const light = 50; // %
  return `hsl(${hue} ${sat}% ${light}%)`;
}

// Simple climate model: ΔT ≈ ECS * log2(C/C0)
function deltaTfromCO2({ co2, C0 = 280, ECS = 3 }) {
  const ratio = co2 / C0;
  const dT = ECS * (Math.log(ratio) / Math.log(2));
  return Math.max(0, dT);
}

// Some landmark points for disaster markers (lon, lat)
const places = [
  { name: "Jakarta", coords: [106.8456, -6.2088] },
  { name: "Tokyo", coords: [139.6917, 35.6895] },
  { name: "Sydney", coords: [151.2093, -33.8688] },
  { name: "Mumbai", coords: [72.8777, 19.076] },
  { name: "Dubai", coords: [55.2708, 25.2048] },
  { name: "Cairo", coords: [31.2357, 30.0444] },
  { name: "Lagos", coords: [3.3792, 6.5244] },
  { name: "London", coords: [-0.1276, 51.5072] },
  { name: "New York", coords: [-74.006, 40.7128] },
  { name: "Los Angeles", coords: [-118.2437, 34.0522] },
  { name: "Rio", coords: [-43.1729, -22.9068] },
  { name: "Santiago", coords: [-70.6693, -33.4489] },
];

export default function GreenhouseSim() {
  // State
  const [co2, setCo2] = useState(420); // ppm (today-ish)
  const [ecs, setEcs] = useState(3); // °C per doubling (best estimate ~3)
  const [play, setPlay] = useState(false);
  const [year, setYear] = useState(2025);
  const [growth, setGrowth] = useState(1.5); // %/yr CO2 growth when playing

  // Derived
  const dT = useMemo(() => deltaTfromCO2({ co2, ECS: ecs }), [co2, ecs]);

  // Animation
  useEffect(() => {
    if (!play) return;
    const id = setInterval(() => {
      setYear((y) => y + 1);
      setCo2((c) => c * (1 + growth / 100));
    }, 800);
    return () => clearInterval(id);
  }, [play, growth]);

  // Build projection-free markers magnitude
  const disasterIntensity = useMemo(() => {
    // Scale icons count by temperature anomaly (0..6°C) → 0..3 icons
    return Math.min(3, Math.floor(dT + 0.5));
  }, [dT]);

  // Tiny educational time series for chart (two scenarios)
  const chartData = useMemo(() => {
    const start = 2025;
    const end = 2100;
    let arr = [];
    let cConst = co2; // hold current as baseline for constant scenario
    let cGrow = co2;
    for (let y = start; y <= end; y++) {
      // Scenario A: CO2 constant after today
      const dT_A = deltaTfromCO2({ co2: cConst, ECS: ecs });
      // Scenario B: CO2 grows at chosen growth rate per year
      const dT_B = deltaTfromCO2({ co2: cGrow, ECS: ecs });
      arr.push({ year: y, "ΔT Stabil": Number(dT_A.toFixed(2)), "ΔT Bertumbuh": Number(dT_B.toFixed(2)) });
      cGrow = cGrow * (1 + growth / 100);
    }
    return arr;
  }, [co2, ecs, growth]);

  // UI helpers
  const reset = () => {
    setCo2(420);
    setEcs(3);
    setGrowth(1.5);
    setYear(2025);
    setPlay(false);
  };

  return (
    <div className="min-h-screen w-full bg-gradient-to-b from-sky-50 to-emerald-50 text-slate-800">
      {/* Header */}
      <header className="sticky top-0 z-10 backdrop-blur supports-[backdrop-filter]:bg-white/60 bg-white/40 border-b">
        <div className="mx-auto max-w-7xl px-4 py-3 flex items-center gap-3">
          <Globe2 className="w-6 h-6" />
          <h1 className="text-xl font-semibold">Greenhouse Effect Interactive</h1>
          <span className="ml-auto text-sm text-slate-600">Tahun: <b>{year}</b></span>
        </div>
      </header>

      {/* Main layout */}
      <main className="mx-auto max-w-7xl p-4 grid grid-cols-1 lg:grid-cols-3 gap-4">
        {/* Map + overlays */}
        <section className="lg:col-span-2 bg-white rounded-2xl shadow p-2">
          <div className="flex items-center gap-2 px-2 py-1">
            <ThermometerSun className="w-5 h-5" />
            <p className="text-sm text-slate-600">Anomali Suhu (estimasi): <b className="tabular-nums">{dT.toFixed(2)}°C</b></p>
          </div>
          <div className="rounded-xl overflow-hidden border">
            <ComposableMap projectionConfig={{ scale: 140 }}>
              <Geographies geography={geoUrl}>
                {({ geographies }) =>
                  geographies.map((geo) => {
                    return (
                      <Geography
                        key={geo.rsmKey}
                        geography={geo}
                        style={{
                          default: { outline: "none" },
                          hover: { outline: "none" },
                          pressed: { outline: "none" },
                        }}
                        fill={tempToColorCooled(dT)}
                        stroke="#ffffff"
                        strokeWidth={0.3}
                      />
                    );
                  })
                }
              </Geographies>

              {/* Disaster markers scale with intensity */}
              {places.map((p, idx) => (
                <Marker key={idx} coordinates={p.coords}>
                  <g transform={`scale(${0.6 + disasterIntensity * 0.2})`}>
                    {/* Choose one of three icons per location based on index */}
                    {idx % 3 === 0 && (
                      <text y={5} textAnchor="middle" fontSize={14} opacity={0.75}>
                        🔥
                      </text>
                    )}
                    {idx % 3 === 1 && (
                      <text y={5} textAnchor="middle" fontSize={14} opacity={0.75}>
                        🌀
                      </text>
                    )}
                    {idx % 3 === 2 && (
                      <text y={5} textAnchor="middle" fontSize={14} opacity={0.75}>
                        🌊
                      </text>
                    )}
                  </g>
                </Marker>
              ))}
            </ComposableMap>
          </div>

          <p className="text-xs text-slate-500 px-2 py-2">Warna peta merepresentasikan pemanasan global rata-rata (semakin merah = lebih panas). Ikon 🔥/🌀/🌊 menunjukkan risiko kebakaran hutan, badai tropis, dan banjir/kenaikan muka air laut yang meningkat seiring suhu.</p>
        </section>

        {/* Controls & readouts */}
        <aside className="bg-white rounded-2xl shadow p-4 space-y-5 h-fit">
          <div className="space-y-2">
            <label className="text-sm font-medium">Konsentrasi CO₂ (ppm)</label>
            <input
              type="range"
              min={280}
              max={1200}
              value={co2}
              onChange={(e) => setCo2(Number(e.target.value))}
              className="w-full"
            />
            <div className="text-sm text-slate-600"><b className="tabular-nums">{co2.toFixed(0)}</b> ppm</div>
          </div>

          <div className="space-y-2">
            <label className="text-sm font-medium">Sensitivitas Iklim (ECS, °C per pelipatan)</label>
            <input
              type="range"
              min={1.5}
              max={4.5}
              step={0.1}
              value={ecs}
              onChange={(e) => setEcs(Number(e.target.value))}
              className="w-full"
            />
            <div className="text-sm text-slate-600"><b className="tabular-nums">{ecs.toFixed(1)}</b>°C / doubling</div>
          </div>

          <div className="space-y-2">
            <label className="text-sm font-medium">Pertumbuhan CO₂ saat animasi (%/tahun)</label>
            <input
              type="range"
              min={0}
              max={3}
              step={0.1}
              value={growth}
              onChange={(e) => setGrowth(Number(e.target.value))}
              className="w-full"
            />
            <div className="text-sm text-slate-600"><b className="tabular-nums">{growth.toFixed(1)}</b>%/tahun</div>
          </div>

          <div className="flex items-center gap-2">
            <button
              onClick={() => setPlay((p) => !p)}
              className={`inline-flex items-center gap-2 rounded-2xl px-3 py-2 shadow ${play ? "bg-rose-600 text-white" : "bg-emerald-600 text-white"}`}
            >
              {play ? <Square className="w-4 h-4" /> : <Play className="w-4 h-4" />} {play ? "Stop" : "Play scenario"}
            </button>
            <button onClick={reset} className="inline-flex items-center gap-2 rounded-2xl px-3 py-2 shadow bg-slate-100">
              <RefreshCcw className="w-4 h-4" /> Reset
            </button>
          </div>

          <div className="text-sm bg-slate-50 rounded-xl p-3 border">
            <p><b>Catatan model:</b> ΔT ≈ ECS × log₂(C/C₀). Ini model sederhana untuk tujuan edukasi, bukan proyeksi resmi.</p>
          </div>
        </aside>

        {/* Chart */}
        <section className="lg:col-span-3 bg-white rounded-2xl shadow p-4">
          <div className="flex items-center gap-2 mb-2">
            <ThermometerSun className="w-5 h-5" />
            <h2 className="font-semibold">Skenario Pemanasan Hingga 2100</h2>
          </div>
          <div className="w-full h-72">
            <ResponsiveContainer width="100%" height="100%">
              <LineChart data={chartData} margin={{ top: 10, right: 20, left: 0, bottom: 0 }}>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="year" tick={{ fontSize: 12 }} />
                <YAxis tick={{ fontSize: 12 }} label={{ value: "ΔT (°C)", angle: -90, position: "insideLeft", offset: -5 }} />
                <Tooltip formatter={(v) => `${v} °C`} />
                <Legend />
                <Line type="monotone" dataKey="ΔT Stabil" dot={false} strokeWidth={2} />
                <Line type="monotone" dataKey="ΔT Bertumbuh" dot={false} strokeWidth={2} />
              </LineChart>
            </ResponsiveContainer>
          </div>
        </section>

        {/* Learning prompts */}
        <section className="lg:col-span-3 grid md:grid-cols-3 gap-3">
          <div className="bg-white rounded-2xl shadow p-4">
            <div className="flex items-center gap-2 mb-1"><FlameKindling className="w-5 h-5" /><h3 className="font-medium">Mengapa CO₂ penting?</h3></div>
            <p className="text-sm text-slate-600">CO₂ menyerap radiasi inframerah dan menahan panas di atmosfer. Pelipatan konsentrasi CO₂ terkait logaritmik dengan pemanasan global rata-rata.</p>
          </div>
          <div className="bg-white rounded-2xl shadow p-4">
            <div className="flex items-center gap-2 mb-1"><CloudRainWind className="w-5 h-5" /><h3 className="font-medium">Dampak yang divisualkan</h3></div>
            <p className="text-sm text-slate-600">Ikon menggambarkan peningkatan risiko kebakaran, badai, dan banjir seiring kenaikan ΔT. Ini ilustratif, bukan peta risiko aktual.</p>
          </div>
          <div className="bg-white rounded-2xl shadow p-4">
            <div className="flex items-center gap-2 mb-1"><Waves className="w-5 h-5" /><h3 className="font-medium">Eksperimen</h3></div>
            <p className="text-sm text-slate-600">Ubah ECS atau laju pertumbuhan CO₂ lalu tekan Play. Diskusikan perbedaan skenario "stabil" vs "bertumbuh" pada grafik.</p>
          </div>
        </section>
      </main>

      <footer className="mx-auto max-w-7xl p-4 text-center text-xs text-slate-500">
        © {new Date().getFullYear()} Tim Kamu — Simulasi edukatif efek rumah kaca.
      </footer>
    </div>
  );
}
