import React, { useState } from 'react';
import { Power, Zap, Activity, Shield, Target } from 'lucide-react';

const ARCHETYPES = [
  { id: '01', name: "LOBO AZUL", color: "#0066FF", role: "Estratega", function: "Planificación, análisis y dirección.", protocol: "Observa. Evalúa. Diseña. Decide. Actúa.", risk: "Sobreanálisis.", sombra: "Duda excesiva." },
  { id: '02', name: "GATO ROSA", color: "#FF00FF", role: "Equilibrador", function: "Regulación emocional.", protocol: "Siente. Acepta. Equilibra. Fluye. Responde.", risk: "Dependencia.", sombra: "Inestabilidad." },
  { id: '03', name: "COBRA VERDE", color: "#39FF14", role: "Adaptador", function: "Transformación y ajuste.", protocol: "Percibe. Ajusta. Transforma. Evoluciona. Avanza.", risk: "Desconfianza.", sombra: "Rigidez." },
  { id: '04', name: "ÁGUILA AMARILLA", color: "#FFFF00", role: "Visionario", function: "Perspectiva y anticipación.", protocol: "Eleva. Observa. Proyecta. Enfoca. Guía.", risk: "Idealismo.", sombra: "Fuga." },
  { id: '05', name: "GORILA ROJO", color: "#FF0000", role: "Ejecutor", function: "Acción y determinación.", protocol: "Enfoca. Comprométete. Golpea. Persiste. Termina.", risk: "Impulsividad.", sombra: "Agresión." },
  { id: '06', name: "ARDILLA NARANJA", color: "#FF6600", role: "Ágil", function: "Velocidad y flexibilidad.", protocol: "Detecta. Reacciona. Muévete. Aprovecha. Adáptate.", risk: "Dispersión.", sombra: "Caos." },
  { id: '07', name: "DELFÍN CELESTE", color: "#00FFFF", role: "Conector", function: "Comunicación y cooperación.", protocol: "Escucha. Comprende. Conecta. Inspira. Une.", risk: "Evitación.", sombra: "Aislamiento." },
  { id: '08', name: "TARÁNTULA PÚRPURA", color: "#9D00FF", role: "Preciso", function: "Exactitud y calidad.", protocol: "Enfoca. Detalla. Perfecciona. Verifica.", risk: "Parálisis.", sombra: "Obsesión." },
  { id: '09', name: "MAPACHE GRIS", color: "#9CA3AF", role: "Ingenioso", function: "Resolución creativa.", protocol: "Observa. Idea. Recicla. Optimiza. Convierte.", risk: "Manipulación.", sombra: "Astucia vacía." },
  { id: '10', name: "OSO MARRÓN", color: "#D2691E", role: "Estable", function: "Protección y resistencia.", protocol: "Sostén. Protege. Resiste. Asegura. Permanece.", risk: "Rigidez.", sombra: "Estancamiento." },
  { id: '11', name: "ZORRO BLANCO", color: "#FFFFFF", role: "Astuto", function: "Ventaja estratégica.", protocol: "Analiza. Influye. Neutraliza. Posiciona. Gana.", risk: "Desconexión.", sombra: "Traición." },
  { id: '12', name: "MURCIÉLAGO ÍNDIGO", color: "#4F46E5", role: "Intuitivo", function: "Detección de patrones ocultos.", protocol: "Siente. Detecta. Intuye. Actúa.", risk: "Paranoia.", sombra: "Alucinación." }
];

export default function TitanCoreV16() {
  const [selected, setSelected] = useState(null);

  return (
    <div className="bg-[#000000] w-full min-h-screen text-white font-mono overflow-x-hidden">
      <style>{`
        @keyframes pulse-energy { 0%, 100% { opacity: 0.5; transform: scale(1); } 50% { opacity: 0.8; transform: scale(1.05); } }
        .titan-card {
          aspect-ratio: 1 / 1.8; border-radius: 22px; border: 1.5px solid rgba(255,255,255,0.08);
          background: linear-gradient(180deg, #111 0%, #000 100%);
          position: relative; transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
          display: flex; flex-direction: column; align-items: center; justify-content: center;
          cursor: pointer; overflow: hidden;
          box-shadow: 0 0 20px rgba(0,0,0,0.5), inset 0 0 15px rgba(255,255,255,0.05);
        }
        .titan-card:hover { transform: scale(1.05); border-color: rgba(255,255,255,0.4); box-shadow: 0 0 30px var(--glow-color); }
        .energy-glow { 
          position: absolute; inset: 0; background: radial-gradient(circle at 50% 50%, var(--glow-color), transparent 70%);
          opacity: 0.15; transition: opacity 0.3s;
        }
        .text-glow { text-shadow: 0 0 10px rgba(255,255,255,0.5); }
      `}</style>

      <div className="max-w-[720px] mx-auto p-6">
        <header className="flex justify-between items-center mb-8 border-b border-[#1a1a1a] pb-6">
          <div className="flex items-center gap-3"><Power className="text-white animate-pulse" size={20} /><span className="text-[10px] tracking-[0.3em] font-bold opacity-60">TITAN-SYS-ONLINE</span></div>
          <div className="flex gap-4">
             {[Zap, Activity, Shield, Target].map((Icon, i) => <Icon key={i} size={14} className="opacity-40 hover:opacity-100 transition-opacity" />)}
          </div>
        </header>

        {!selected ? (
          <div className="grid grid-cols-3 gap-5">
            {ARCHETYPES.map((ar) => (
              <div key={ar.id} className="titan-card" style={{ '--glow-color': ar.color }} onClick={() => setSelected(ar)}>
                <div className="energy-glow"></div>
                <span className="text-[15px] font-[900] text-center tracking-[0.05em] text-glow relative z-10">{ar.name}</span>
                <div className="w-12 h-1 rounded-full mt-4" style={{ background: ar.color, boxShadow: `0 0 10px ${ar.color}` }}></div>
              </div>
            ))}
          </div>
        ) : (
          <div className="animate-in fade-in zoom-in-95 duration-500">
            <button onClick={() => setSelected(null)} className="text-[10px] tracking-[0.3em] text-[#666] uppercase mb-8 hover:text-white transition-colors">← RETORNAR ARSENAL</button>
            <div className="relative p-8 border border-[#333] rounded-[40px] bg-black shadow-[0_0_80px_rgba(0,0,0,0.8)]">
              <div className="absolute inset-0 opacity-20 blur-3xl" style={{ background: selected.color }}></div>
              <h2 className="text-4xl font-black italic mb-8 relative z-10" style={{ color: selected.color, filter: 'drop-shadow(0 0 15px rgba(255,255,255,0.3))' }}>{selected.name}</h2>
              <div className="space-y-8 relative z-10">
                {[ {l:"FUNCIÓN", v:selected.function}, {l:"PROTOCOLO", v:selected.protocol}, {l:"RIESGO", v:selected.risk}, {l:"SOMBRA", v:selected.sombra} ].map(i => (
                  <div key={i.l} className="border-l-2 pl-6" style={{ borderColor: selected.color }}>
                    <p className="text-[10px] tracking-[0.25em] mb-2 opacity-50 uppercase">{i.l}</p>
                    <p className="text-[14px] leading-relaxed text-white font-medium tracking-wide">{i.v}</p>
                  </div>
                ))}
              </div>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
