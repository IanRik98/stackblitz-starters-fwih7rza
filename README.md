import React from 'react';
import { PlusCircle, BookOpen, Users, Box, ArrowRight, Settings, QrCode } from 'lucide-react';

// Componente para las Tarjetas de Métricas Rápidas
const StatCard = ({ title, value, icon: Icon, color }: any) => (
  <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-center gap-4">
    <div className={p-3 rounded-xl ${color}}>
      <Icon size={24} className="text-white" />
    </div>
    <div>
      <p className="text-slate-500 text-sm font-medium">{title}</p>
      <h3 className="text-2xl font-bold text-slate-800">{value}</h3>
    </div>
  </div>
);

// Componente para las Tarjetas de Cajas de Aprendizaje
const SLBCard = ({ title, grade, bookPage, status }: any) => (
  <div className="bg-white rounded-2xl overflow-hidden shadow-md border border-slate-100 hover:shadow-lg transition-shadow">
    <div className="h-32 bg-gradient-to-r from-blue-500 to-indigo-600 p-4 flex justify-end">
      <span className="bg-white/20 backdrop-blur-md text-white text-xs px-3 py-1 rounded-full h-fit">
        {status}
      </span>
    </div>
    <div className="p-5">
      <h4 className="text-lg font-bold text-slate-800 mb-1">{title}</h4>
      <div className="flex flex-col gap-2 text-sm text-slate-600 mb-4">
        <span className="flex items-center gap-2">
          <BookOpen size={16} className="text-blue-500" /> Grado: {grade}
        </span>
        <span className="flex items-center gap-2">
          <QrCode size={16} className="text-orange-500" /> Pág. Libro: {bookPage}
        </span>
      </div>
      <button className="w-full py-2 bg-slate-50 hover:bg-orange-50 text-slate-700 hover:text-orange-600 font-semibold rounded-xl transition-colors flex items-center justify-center gap-2 border border-slate-200 hover:border-orange-200">
        Gestionar Caja <ArrowRight size={18} />
      </button>
    </div>
  </div>
);

export default function DashboardNormalista() {
  return (
    <div className="min-h-screen bg-[#F8F9FA] p-6 lg:p-10">
      <header className="flex flex-col md:flex-row justify-between items-start md:items-center mb-10 gap-4">
        <div>
          <h1 className="text-3xl font-bold text-slate-900">¡Hola, Maestro/a! 👋</h1>
          <p className="text-slate-500">Bienvenido al centro de creación de Smart Learning Boxes.</p>
        </div>
        <button className="bg-[#FF8C42] hover:bg-[#e67e3a] text-white px-6 py-3 rounded-2xl font-bold flex items-center gap-2 shadow-lg shadow-orange-200 transition-all transform hover:scale-105">
          <PlusCircle size={22} /> Nueva Smart Box
        </button>
      </header>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
        <StatCard title="Mis Cajas Activas" value="12" icon={Box} color="bg-blue-500" />
        <StatCard title="Niños Impactados" value="+340" icon={Users} color="bg-green-500" />
        <StatCard title="Interacciones IA" value="1,205" icon={Settings} color="bg-orange-500" />
      </div>

      <section>
        <div className="flex items-center justify-between mb-6">
          <h2 className="text-2xl font-bold text-slate-800">Mis Proyectos Recientes</h2>
          <button className="text-blue-600 font-semibold hover:underline">Ver todos</button>
        </div>
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
          <SLBCard title="El Ciclo del Agua" grade="4° Primaria" bookPage="78-82" status="Activo" />
          <SLBCard title="Sistema Solar" grade="5° Primaria" bookPage="120" status="Borrador" />
          <SLBCard title="Civilizaciones" grade="6° Primaria" bookPage="45" status="Activo" />
        </div>
      </section>
    </div>
  );
}"use client";
import React, { useState } from 'react';
import { Book, Cpu, ShieldCheck, Video, MessageSquare, Save, ArrowLeft, ArrowRight } from 'lucide-react';

export default function NewBoxForm() {
  const [step, setStep] = useState(1);
  const nextStep = () => setStep(step + 1);
  const prevStep = () => setStep(step - 1);

  return (
    <div className="max-w-4xl mx-auto bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
      {/* Barra de Progreso Instruccional */}
      <div className="bg-slate-50 p-6 border-b border-slate-100">
        <div className="flex justify-between items-center mb-4">
          {[1, 2, 3].map((num) => (
            <div key={num} className="flex items-center gap-2">
              <div className={`w-10 h-10 rounded-full flex items-center justify-center font-bold transition-colors ${
                step >= num ? 'bg-[#FF8C42] text-white' : 'bg-slate-200 text-slate-500'
              }`}>
                {num}
              </div>
              <span className={hidden md:block font-medium ${step >= num ? 'text-slate-800' : 'text-slate-400'}}>
                {num === 1 ? 'Cimentación' : num === 2 ? 'Arquitectura' : 'Mediación IA'}
              </span>
              {num < 3 && <div className="w-12 h-1 bg-slate-200 mx-2 rounded-full" />}
            </div>
          ))}
        </div>
      </div>

      <div className="p-8">
        {/* PASO 1: CIMENTACIÓN (Curación de contenidos) */}
        {step === 1 && (
          <div className="space-y-6 animate-in fade-in duration-500">
            <div className="flex items-center gap-3 mb-4">
              <Book className="text-[#2A52BE]" size={28} />
              <h2 className="text-2xl font-bold text-slate-800">Curación de Contenidos</h2>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-2">Título del Proyecto</label>
                <input type="text" placeholder="Ej. El Ciclo del Agua" className="w-full p-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-400 outline-none" />
              </div>
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-2">Grado Educativo</label>
                <select className="w-full p-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-400 outline-none bg-white">
                  <option>1° de Primaria</option>
                  <option>4° de Primaria</option>
                  <option>6° de Primaria</option>
                </select>
              </div>
            </div>
            <div>
              <label className="block text-sm font-semibold text-slate-700 mb-2 flex items-center gap-2">
                <ShieldCheck size={18} className="text-green-500" /> Análisis Ético y Netiqueta
              </label>
              <textarea placeholder="Describe el plan de contingencia pedagógica y seguridad de datos..." className="w-full p-3 h-28 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-400 outline-none" />
            </div>
          </div>
        )}

        {/* PASO 2: ARQUITECTURA (Saber hacer) */}
        {step === 2 && (
          <div className="space-y-6 animate-in slide-in-from-right duration-500">
            <div className="flex items-center gap-3 mb-4">
              <Cpu className="text-orange-500" size={28} />
              <h2 className="text-2xl font-bold text-slate-800">Estructura de la Smart Box</h2>
            </div>
            <div className="p-4 bg-orange-50 rounded-2xl border border-orange-100 flex gap-4 items-start">
              <div className="bg-white p-2 rounded-lg shadow-sm">💡</div>
              <p className="text-sm text-orange-800">Asegúrate de mapear los disparadores físicos con las experiencias aumentadas mediante el modelo <b>ADDIE</b>.</p>
            </div>
            <div>
              <label className="block text-sm font-semibold text-slate-700 mb-2">Disparadores Analógicos (Material Concreto)</label>
              <input type="text" placeholder="Ej. Tarjetas de madera, maquetas impresas, semillas" className="w-full p-3 rounded-xl border border-slate-200" />
            </div>
            <div>
              <label className="block text-sm font-semibold text-slate-700 mb-2">Guion Pedagógico del Avatar</label>
              <textarea placeholder="Redacta las líneas exactas que el avatar dirá mediante Realidad Aumentada..." className="w-full p-3 h-32 rounded-xl border border-slate-200" />
            </div>
          </div>
        )}

        {/* PASO 3: MEDIACIÓN IA (Entrega tecnológica) */}
        {step === 3 && (
          <div className="space-y-6 animate-in slide-in-from-right duration-500 text-center py-10">
            <div className="p-5 bg-green-100 rounded-full text-green-600 w-fit mx-auto">
              <Video size={48} />
            </div>
            <h2 className="text-2xl font-bold text-slate-800">¡Todo Listo para la Mediación!</h2>
            <p className="text-slate-500 max-w-md mx-auto">Vincula el video del avatar interactivo generado por IA y el Chatbot del estudiante.</p>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mt-8">
              <div className="p-6 border-2 border-dashed border-slate-200 rounded-2xl hover:border-blue-400 cursor-pointer group transition-colors">
                <Video className="mx-auto mb-2 text-slate-400 group-hover:text-blue-500" />
                <span className="text-sm font-medium">Subir Video del Avatar</span>
              </div>
              <div className="p-6 border-2 border-dashed border-slate-200 rounded-2xl hover:border-orange-400 cursor-pointer group transition-colors">
                <MessageSquare className="mx-auto mb-2 text-slate-400 group-hover:text-orange-500" />
                <span className="text-sm font-medium">Vincular Código del Chatbot</span>
              </div>
            </div>
          </div>
        )}

        {/* Botones de Navegación */}
        <div className="mt-12 flex justify-between">
          <button onClick={prevStep} disabled={step === 1} className={flex items-center gap-2 px-6 py-3 rounded-xl font-bold transition-all ${step === 1 ? 'opacity-0 pointer-events-none' : 'text-slate-500 hover:bg-slate-100'}}>
            <ArrowLeft size={20} /> Atrás
          </button>
          {step < 3 ? (
            <button onClick={nextStep} className="bg-[#2A52BE] text-white px-8 py-3 rounded-xl font-bold flex items-center gap-2 hover:bg-blue-700 shadow-md transition-all">
              Siguiente <ArrowRight size={20} />
            </button>
          ) : (
            <button className="bg-[#06D6A0] text-white px-8 py-3 rounded-xl font-bold flex items-center gap-2 hover:bg-green-600 shadow-md transition-all">
              <Save size={20} /> Publicar Smart Box
            </button>
          )}
        </div>
      </div>
    </div>
  );
}-- Tabla unificada de proyectos Smart Learning Box
CREATE TABLE smart_boxes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  maestro_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  titulo TEXT NOT NULL,
  grado TEXT NOT NULL,
  pagina_libro TEXT,
  analisis_etico TEXT,
  disparadores_analogicos TEXT[], -- Lista de objetos físicos vinculados
  guion_avatar TEXT,
  avatar_url TEXT, -- Almacenamiento seguro del archivo de video
  chatbot_config JSONB, -- Almacena parámetros específicos del prompt del bot
  publicado BOOLEAN DEFAULT false
);

-- Habilitación estricta de seguridad a nivel fila
ALTER TABLE smart_boxes ENABLE ROW LEVEL SECURITY;

-- Regla: Los normalistas sólo pueden ver, editar o borrar sus propios esquemas
CREATE POLICY "Maestros pueden gestionar sus propias cajas" 
ON smart_boxes FOR ALL 
USING (auth.uid() = maestro_id);
"use client";
import React, { useState } from 'react';
import { MessageSquare, Volume2, Mic, Send, X, Sparkles } from 'lucide-react';

export default function VisorEstudianteAR({ boxData }: any) {
  const [showChat, setShowChat] = useState(false);
  const [messages, setMessages] = useState([
    { role: 'assistant', content: ¡Hola! Soy tu Tutor de Bolsillo de la caja "${boxData?.titulo || 'Ciencias'}". ¿Qué descubriremos juntos hoy? }
  ]);
  const [input, setInput] = useState('');

  const enviarMensaje = () => {
    if (!input.trim()) return;
    setMessages([...messages, { role: 'user', content: input }]);
    setInput('');
    // Conexión simulada con OpenAI usando Pedagogía Dialogante/Socrática
    setTimeout(() => {
      setMessages(prev => [...prev, { 
        role: 'assistant', 
        content: '¡Gran pregunta! En lugar de darte la respuesta, pensemos: ¿Qué pasa con el agua cuando el sol la calienta mucho en un vaso?' 
      }]);
    }, 1000);
  };

  return (
    <div className="relative w-full h-screen bg-slate-900 overflow-hidden text-white font-quicksand">
      {/* Capa de cámara simulada de Realidad Aumentada */}
      <div className="absolute inset-0 flex items-center justify-center bg-gradient-to-b from-slate-800 to-black">
        <p className="text-sm tracking-widest text-slate-400 animate-pulse font-montserrat">
          📸 ESCANEANDO MARCADOR FÍSICO...
        </p>
      </div>

      {/* Panel inferior (HUD del Estudiante) */}
      <div className="absolute bottom-8 left-0 right-0 z-10 flex justify-around items-center px-6">
        <button 
          onClick={() => setShowChat(true)}
          className="bg-white/20 backdrop-blur-xl p-5 rounded-full border-2 border-white shadow-xl active:scale-90 transition-transform"
        >
          <MessageSquare size={32} className="text-white" />
        </button>
        <div className="bg-white/10 backdrop-blur-md px-6 py-3 rounded-full border border-white/20 text-sm font-medium">
          Libro pág. {boxData?.bookPage || '78'}
        </div>
      </div>

      {/* MODAL IA: Tutor de Bolsillo (Pedagogía Socrática) */}
      {showChat && (
        <div className="fixed inset-0 z-50 bg-white flex flex-col text-slate-800 animate-in slide-in-from-bottom duration-300">
          <div className="bg-[#2A52BE] p-4 flex items-center justify-between text-white shadow-md">
            <div className="flex items-center gap-3">
              <div className="bg-white/20 p-2 rounded-full"><Sparkles size={20} /></div>
              <div>
                <h3 className="font-bold font-montserrat">Tutor de Bolsillo</h3>
                <p className="text-xs opacity-75">Método de Preguntas Guía</p>
              </div>
            </div>
            <button onClick={() => setShowChat(false)} className="p-2 hover:bg-white/10 rounded-full">
              <X size={24} />
            </button>
          </div>

          {/* Caja de mensajes */}
          <div className="flex-1 overflow-y-auto p-4 space-y-4 bg-slate-50">
            {messages.map((m, i) => (
              <div key={i} className={flex ${m.role === 'user' ? 'justify-end' : 'justify-start'}}>
                <div className={`max-w-[85%] p-4 rounded-2xl shadow-sm ${
                  m.role === 'user' ? 'bg-[#FF8C42] text-white rounded-tr-none' : 'bg-white text-slate-800 rounded-tl-none border'
                }`}>
                  <p className="text-sm leading-relaxed">{m.content}</p>
                  {m.role === 'assistant' && (
                    <button className="mt-2 text-[#2A52BE] flex items-center gap-1 text-xs font-bold active:opacity-60">
                      <Volume2 size={14} /> Escuchar guía
                    </button>
                  )}
                </div>
              </div>
            ))}
          </div>

          {/* Formulario de envío del niño */}
          <div className="p-4 bg-white border-t flex items-center gap-2">
            <button className="p-3 bg-slate-100 text-slate-500 rounded-full hover:bg-blue-50 hover:text-blue-600">
              <Mic size={24} />
            </button>
            <input 
              value={input} 
              onChange={(e) => setInput(e.target.value)}
              onKeyDown={(e) => e.key === 'Enter' && enviarMensaje()}
              placeholder="Hazme una pregunta sobre tu caja..." 
              className="flex-1 p-3 bg-slate-50 rounded-2xl outline-none focus:ring-2 focus:ring-blue-400 text-sm border-none"
            />
            <button onClick={enviarMensaje} className="p-3 bg-[#2A52BE] text-white rounded-full shadow-md">
              <Send size={22} />
            </button>
          </div>
        </div>
      )}
    </div>
  );
}