import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  onAuthStateChanged, 
  signInAnonymously,
  signInWithCustomToken
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  addDoc, 
  onSnapshot, 
  query,
  deleteDoc,
  doc
} from 'firebase/firestore';

// ─── CONFIGURATION ───────────────────────────────────────
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'sau-faculty-portal-v1';

const ADMIN_SECRET = "Hridoyy884";

const THEORY_COURSES = [
  { code: "ABOT 151", name: "Aquatic Botany", emoji: "🌿" },
  { code: "AERM 151", name: "Limnology", emoji: "💧" },
  { code: "AERM 153", name: "Fisheries Resources", emoji: "🐟" },
  { code: "AFES 151", name: "Mangrove Ecosystem & Management", emoji: "🌊" },
  { code: "AGEC 159", name: "Fisheries Economics", emoji: "💰" },
  { code: "AQUA 151", name: "Freshwater Aquaculture", emoji: "🐠" },
  { code: "FBGN 151", name: "Ichthyology", emoji: "🐡" },
  { code: "FBGN 153", name: "Biology of Farmed Fish & Shellfish", emoji: "🦐" },
];

const PRACTICAL_COURSES = [
  { code: "ABOT 152", name: "Aquatic Botany", emoji: "🔬" },
  { code: "AERM 152", name: "Limnology", emoji: "🔬" },
  { code: "AQUA 152", name: "Freshwater Aquaculture", emoji: "🔬" },
  { code: "FBGN 152", name: "Ichthyology", emoji: "🔬" },
];

// ─── COMPONENTS ──────────────────────────────────────────

const SeaCreature = ({ type, delay, top, duration, size }) => {
  const icons = {
    whale: "🐋",
    turtle: "🐢",
    fish: "🐟",
    tropical: "🐠",
    blowfish: "🐡",
    squid: "🦑",
    shrimp: "🦐",
    jellyfish: "🪼",
    shark: "🦈",
    dolphin: "🐬"
  };

  return (
    <div 
      className="fixed pointer-events-none z-0 animate-sea-swim opacity-20 select-none"
      style={{
        top: `${top}%`,
        left: '-100px',
        animationDelay: `${delay}s`,
        animationDuration: `${duration}s`,
        fontSize: `${size}px`
      }}
    >
      {icons[type]}
      <style>{`
        @keyframes sea-swim {
          0% { transform: translateX(-10vw) scaleX(1); }
          49% { transform: translateX(110vw) scaleX(1); }
          50% { transform: translateX(110vw) scaleX(-1); }
          99% { transform: translateX(-10vw) scaleX(-1); }
          100% { transform: translateX(-10vw) scaleX(1); }
        }
        .animate-sea-swim {
          animation: sea-swim linear infinite;
        }
      `}</style>
    </div>
  );
};

const UnderwaterWorld = () => {
  const creatures = [
    { type: 'whale', top: 20, delay: 0, duration: 45, size: 80 },
    { type: 'whale', top: 70, delay: 20, duration: 60, size: 60 },
    { type: 'turtle', top: 40, delay: 5, duration: 35, size: 40 },
    { type: 'turtle', top: 85, delay: 15, duration: 40, size: 35 },
    { type: 'jellyfish', top: 10, delay: 2, duration: 25, size: 30 },
    { type: 'jellyfish', top: 55, delay: 12, duration: 30, size: 45 },
    { type: 'shark', top: 30, delay: 25, duration: 20, size: 50 },
    { type: 'dolphin', top: 15, delay: 8, duration: 18, size: 45 },
    ...Array.from({ length: 22 }).map((_, i) => ({
      type: ['fish', 'tropical', 'blowfish', 'shrimp', 'squid'][i % 5],
      top: 10 + Math.random() * 80,
      delay: Math.random() * 30,
      duration: 15 + Math.random() * 20,
      size: 15 + Math.random() * 15
    }))
  ];

  return (
    <div className="fixed inset-0 overflow-hidden pointer-events-none">
      {creatures.map((c, i) => (
        <SeaCreature key={i} {...c} />
      ))}
    </div>
  );
};

const WaterEffect = () => {
  const canvasRef = useRef(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    let width, height;
    let ripples = [];
    let bubbles = [];

    const resize = () => {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    };

    const createRipple = (x, y) => {
      ripples.push({ x, y, r: 0, opacity: 0.5 });
      // Generate a burst of bubbles on click
      for (let i = 0; i < 8; i++) {
        bubbles.push({
          x: x + (Math.random() - 0.5) * 40,
          y: y + (Math.random() - 0.5) * 40,
          vx: (Math.random() - 0.5) * 2,
          vy: -Math.random() * 3 - 1,
          radius: Math.random() * 6 + 2,
          opacity: 0.6 + Math.random() * 0.4
        });
      }
    };

    const animate = () => {
      ctx.clearRect(0, 0, width, height);
      
      // Ambient ripples
      if (Math.random() < 0.02) createRipple(Math.random() * width, Math.random() * height);
      
      // Process Ripples
      ripples = ripples.filter(ripple => {
        ripple.r += 1.5;
        ripple.opacity -= 0.005;
        ctx.beginPath();
        ctx.arc(ripple.x, ripple.y, ripple.r, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(173, 232, 244, ${ripple.opacity})`;
        ctx.lineWidth = 2;
        ctx.stroke();
        return ripple.opacity > 0;
      });

      // Process Click Bubbles
      bubbles = bubbles.filter(b => {
        b.x += b.vx;
        b.y += b.vy;
        b.opacity -= 0.005;
        
        ctx.beginPath();
        ctx.arc(b.x, b.y, b.radius, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(255, 255, 255, ${b.opacity * 0.5})`;
        ctx.fillStyle = `rgba(255, 255, 255, ${b.opacity * 0.2})`;
        ctx.lineWidth = 1;
        ctx.fill();
        ctx.stroke();

        // Highlight/shine on bubble
        ctx.beginPath();
        ctx.arc(b.x - b.radius * 0.3, b.y - b.radius * 0.3, b.radius * 0.2, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${b.opacity * 0.8})`;
        ctx.fill();

        return b.opacity > 0 && b.y > -50;
      });

      requestAnimationFrame(animate);
    };

    window.addEventListener('resize', resize);
    resize();
    animate();
    const handleClick = (e) => createRipple(e.clientX, e.clientY);
    window.addEventListener('mousedown', handleClick);
    return () => {
      window.removeEventListener('resize', resize);
      window.removeEventListener('mousedown', handleClick);
    };
  }, []);

  return <canvas ref={canvasRef} className="fixed inset-0 pointer-events-none z-0 opacity-40" />;
};

export default function App() {
  const [user, setUser] = useState(null);
  const [isCRSession, setIsCRSession] = useState(false);
  const [isLoggingIn, setIsLoggingIn] = useState(false);
  const [tokenIn, setTokenIn] = useState("");
  const [loading, setLoading] = useState(true);
  const [activeTab, setActiveTab] = useState("files");
  const [fileSubTab, setFileSubTab] = useState("theory");
  const [notices, setNotices] = useState([]);
  const [files, setFiles] = useState([]);
  const [status, setStatus] = useState("");
  const [uploadMode, setUploadMode] = useState("file"); 
  
  const fileRef = useRef(null);

  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (e) { 
        console.error("Auth failed:", e); 
      } finally { 
        setLoading(false); 
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => setUser(u));
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user) return;
    const noticesRef = collection(db, 'artifacts', appId, 'public', 'data', 'notices');
    const filesRef = collection(db, 'artifacts', appId, 'public', 'data', 'lecture_sheets');
    
    const unsubNotices = onSnapshot(query(noticesRef), 
      (s) => setNotices(s.docs.map(d => ({ id: d.id, ...d.data() }))), 
      (e) => console.error("Notice stream error:", e)
    );
    const unsubFiles = onSnapshot(query(filesRef), 
      (s) => setFiles(s.docs.map(d => ({ id: d.id, ...d.data() }))), 
      (e) => console.error("File stream error:", e)
    );
    return () => { unsubNotices(); unsubFiles(); };
  }, [user]);

  const handleCRLogin = (e) => {
    e.preventDefault();
    if (tokenIn.trim() === ADMIN_SECRET) {
      setIsCRSession(true);
      setIsLoggingIn(false);
      setActiveTab("admin");
      setTokenIn("");
      setStatus("Access Granted");
    } else {
      setStatus("Invalid Code");
    }
    setTimeout(() => setStatus(""), 3000);
  };

  const deleteItem = async (colName, id) => {
    if (!isCRSession || !user) return;
    try {
      await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', colName, id));
      setStatus("Removed");
    } catch (e) { setStatus("Error"); }
    setTimeout(() => setStatus(""), 3000);
  };

  const postNotice = async (e) => {
    e.preventDefault();
    if (!user) return;
    const formData = new FormData(e.target);
    try {
      await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'notices'), {
        title: formData.get('title'),
        content: formData.get('content'),
        type: formData.get('type'),
        date: new Date().toLocaleDateString(),
        timestamp: Date.now()
      });
      setStatus("Notice Sent");
      e.target.reset();
    } catch (err) { setStatus("Error"); }
  };

  const uploadResource = async (e) => {
    e.preventDefault();
    if (!user) return;
    const formData = new FormData(e.target);
    const courseCode = formData.get('courseCode');
    const courseType = formData.get('courseType');
    
    if (uploadMode === 'file') {
      const file = fileRef.current?.files[0];
      if (!file || file.size > 800000) {
        setStatus(file ? "File Too Large" : "No File");
        return;
      }
      const reader = new FileReader();
      reader.readAsDataURL(file);
      reader.onload = async () => {
        try {
          await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'lecture_sheets'), {
            name: file.name, courseCode, courseType, size: (file.size / 1024).toFixed(0) + " KB",
            date: new Date().toLocaleDateString(),
            fileData: reader.result, timestamp: Date.now()
          });
          setStatus("Success!");
          e.target.reset();
        } catch (err) { setStatus("Upload Error"); }
      };
    } else {
      try {
        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'lecture_sheets'), {
          name: formData.get('fileName'), courseCode, courseType, size: "Link",
          date: new Date().toLocaleDateString(),
          fileData: formData.get('externalUrl'), timestamp: Date.now()
        });
        setStatus("Success!");
        e.target.reset();
      } catch (err) { setStatus("Error"); }
    }
  };

  if (loading) return <div className="min-h-screen bg-[#001219] flex items-center justify-center text-cyan-400 font-sans tracking-widest">DIVING INTO THE ABYSS...</div>;

  return (
    <div className="min-h-screen bg-[#001219] text-[#ade8f4] font-serif relative overflow-x-hidden">
      <WaterEffect />
      <UnderwaterWorld />

      {isLoggingIn && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-[#001219]/90 backdrop-blur-md p-4">
          <div className="bg-[#002129] border border-cyan-500/30 p-8 rounded-3xl w-full max-w-sm shadow-2xl relative">
            <button onClick={() => setIsLoggingIn(false)} className="absolute top-4 right-4 text-cyan-700 hover:text-white transition-colors">✕</button>
            <h2 className="text-xl font-bold text-cyan-400 text-center mb-6 uppercase tracking-widest">CR Login</h2>
            <form onSubmit={handleCRLogin} className="space-y-4">
              <input type="password" value={tokenIn} onChange={(e) => setTokenIn(e.target.value)} placeholder="Secret Key" className="w-full bg-[#001219] border border-cyan-900/50 p-4 rounded-2xl text-center text-white outline-none focus:border-cyan-400" required />
              <button className="w-full bg-cyan-600 hover:bg-cyan-500 py-4 rounded-2xl font-bold uppercase text-xs tracking-widest text-white shadow-lg shadow-cyan-900/20">Login</button>
            </form>
          </div>
        </div>
      )}

      <header className="pt-16 pb-6 px-6 relative z-40">
        <div className="max-w-4xl mx-auto flex flex-col items-center text-center">
          <div className="mb-8 p-6 px-10 rounded-[2.5rem] bg-[#002129]/40 border border-cyan-500/20 backdrop-blur-sm shadow-2xl">
            <h1 className="text-3xl md:text-5xl font-black text-white tracking-tight uppercase leading-none">
              Sher-e-Bangla
            </h1>
            <div className="h-px w-2/3 bg-cyan-500/30 mx-auto my-3" />
            <h1 className="text-2xl md:text-3xl font-black text-cyan-400 tracking-wider uppercase leading-none">
              Agricultural University
            </h1>
          </div>
          
          <h1 className="text-2xl md:text-4xl font-bold text-white tracking-tight leading-tight">
            Faculty of Fisheries and Marine Science
          </h1>
          <h2 className="text-lg md:text-xl text-cyan-400 font-sans tracking-[0.15em] uppercase mt-2 font-black">
            Level 1 Semester 2
          </h2>
          <div className="mt-8 flex gap-4">
             <button onClick={() => setIsLoggingIn(true)} className="text-[10px] bg-cyan-900/40 text-cyan-300 border border-cyan-700/50 px-6 py-2.5 rounded-full hover:bg-cyan-900/70 font-sans font-bold uppercase transition-all">CR Panel</button>
          </div>
        </div>
      </header>

      <nav className="border-y border-cyan-900/20 bg-[#001219]/40 backdrop-blur-md sticky top-0 z-30 shadow-2xl">
        <div className="max-w-4xl mx-auto flex gap-10 px-6 overflow-x-auto no-scrollbar justify-center">
          {['files', 'notices', 'admin'].map(tab => (
            (tab !== 'admin' || isCRSession) && (
              <button key={tab} onClick={() => setActiveTab(tab)} className={`py-5 whitespace-nowrap text-[11px] font-sans uppercase tracking-[0.2em] font-black border-b-2 transition-all ${activeTab === tab ? 'border-cyan-400 text-cyan-400' : 'border-transparent text-cyan-900 hover:text-cyan-600'}`}>
                {tab === 'files' ? '📚 Resource Vault' : tab === 'notices' ? '📢 Notice Board' : '⚙️ Management'}
              </button>
            )
          ))}
        </div>
      </nav>

      <main className="max-w-4xl mx-auto p-6 pb-32 relative z-10">
        {activeTab === 'files' && (
          <div className="animate-in fade-in duration-700">
            <div className="flex justify-center gap-4 mb-10">
              <button onClick={() => setFileSubTab('theory')} className={`px-10 py-3 rounded-2xl text-[10px] font-sans font-black uppercase tracking-widest transition-all ${fileSubTab === 'theory' ? 'bg-cyan-500 text-[#001219] shadow-xl' : 'bg-cyan-950/30 text-cyan-700 border border-cyan-900/30'}`}>Theory</button>
              <button onClick={() => setFileSubTab('practical')} className={`px-10 py-3 rounded-2xl text-[10px] font-sans font-black uppercase tracking-widest transition-all ${fileSubTab === 'practical' ? 'bg-cyan-500 text-[#001219] shadow-xl' : 'bg-cyan-950/30 text-cyan-700 border border-cyan-900/30'}`}>Practical</button>
            </div>
            
            <div className="grid gap-8">
              {(fileSubTab === 'theory' ? THEORY_COURSES : PRACTICAL_COURSES).map(course => {
                const courseFiles = files.filter(f => f.courseCode === course.code && f.courseType === fileSubTab);
                return (
                  <div key={course.code} className="bg-[#002129]/70 backdrop-blur-xl rounded-[2.5rem] border border-cyan-900/40 overflow-hidden shadow-2xl group transition-all hover:border-cyan-500/20">
                    <div className="p-8 flex items-center gap-6 bg-gradient-to-r from-cyan-950/50 to-transparent border-b border-cyan-900/30">
                      <div className="text-4xl w-16 h-16 flex items-center justify-center bg-[#001219] rounded-3xl border border-cyan-500/20 group-hover:rotate-6 transition-transform shadow-inner">{course.emoji}</div>
                      <div>
                        <div className="text-[11px] text-cyan-500 font-black uppercase tracking-widest mb-1">{course.code}</div>
                        <div className="text-white font-bold text-xl tracking-tight">{course.name}</div>
                      </div>
                    </div>
                    <div className="divide-y divide-cyan-900/30 font-sans">
                      {courseFiles.length === 0 ? <div className="p-10 text-[11px] text-cyan-900 font-bold uppercase tracking-widest text-center italic">Waiting for discovery in this sector...</div> : 
                        courseFiles.sort((a,b) => b.timestamp - a.timestamp).map(f => (
                          <div key={f.id} className="p-6 px-10 flex justify-between items-center hover:bg-cyan-500/[0.03] transition-colors group/item">
                            <div>
                              <div className="text-sm text-cyan-50 font-bold tracking-wide group-hover/item:text-white">{f.name}</div>
                              <div className="text-[9px] text-cyan-700 font-black uppercase mt-2 tracking-[0.15em] flex gap-3">
                                <span>{f.date}</span>
                                <span className="opacity-30">|</span>
                                <span>{f.size}</span>
                              </div>
                            </div>
                            <div className="flex items-center gap-6">
                              {isCRSession && (
                                <button onClick={() => deleteItem('lecture_sheets', f.id)} className="text-red-500/50 hover:text-red-500 transition-colors opacity-0 group-hover/item:opacity-100">Delete</button>
                              )}
                              <a href={f.fileData} target="_blank" rel="noopener noreferrer" className="text-[10px] text-cyan-400 hover:text-[#001219] hover:bg-cyan-400 font-black tracking-widest uppercase border border-cyan-400/30 px-6 py-3 rounded-2xl transition-all shadow-lg active:scale-95">Download</a>
                            </div>
                          </div>
                        ))
                      }
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {activeTab === 'notices' && (
          <div className="space-y-8 animate-in fade-in slide-in-from-bottom-8 duration-700">
            {notices.length === 0 ? <div className="text-center py-32 text-cyan-900 text-xs font-black uppercase tracking-[0.4em]">Atmospheric Silence: No Broadcasts</div> : 
              notices.sort((a,b) => b.timestamp - a.timestamp).map(n => (
                <div key={n.id} className="bg-[#002129]/80 backdrop-blur-2xl border border-cyan-500/10 p-10 rounded-[3rem] relative shadow-2xl group overflow-hidden">
                  <div className={`absolute top-0 left-0 w-2 h-full ${n.type === 'urgent' ? 'bg-red-500 shadow-[0_0_20px_rgba(239,68,68,0.3)]' : 'bg-cyan-400 shadow-[0_0_20px_rgba(34,211,238,0.3)]'}`} />
                  <div className="flex justify-between items-start mb-6">
                    <h3 className="text-2xl font-bold text-white leading-tight pr-12">{n.title}</h3>
                    <span className={`text-[10px] tracking-widest uppercase font-black px-5 py-2 rounded-full border ${n.type === 'urgent' ? 'bg-red-500/10 text-red-400 border-red-500/20' : 'bg-cyan-400/10 text-cyan-400 border-cyan-400/20'}`}>{n.type}</span>
                  </div>
                  <p className="text-cyan-100/70 text-base leading-relaxed mb-8 font-sans whitespace-pre-wrap">{n.content}</p>
                  <div className="flex justify-between items-center border-t border-cyan-900/30 pt-6">
                    <div className="text-[10px] text-cyan-800 font-sans tracking-widest uppercase font-black">{n.date}</div>
                    {isCRSession && (
                      <button onClick={() => deleteItem('notices', n.id)} className="text-red-500 hover:text-red-400 text-[10px] font-black uppercase tracking-widest">Delete Broadast</button>
                    )}
                  </div>
                </div>
              ))
            }
          </div>
        )}

        {activeTab === 'admin' && isCRSession && (
          <div className="grid md:grid-cols-2 gap-10 animate-in slide-in-from-bottom-8 duration-700">
             <form onSubmit={postNotice} className="bg-[#002129]/90 backdrop-blur-3xl border border-cyan-500/20 p-10 rounded-[2.5rem] shadow-2xl">
              <h2 className="text-cyan-400 font-black mb-10 uppercase text-[11px] tracking-[0.3em] flex items-center gap-3">New Transmission</h2>
              <div className="space-y-6">
                <input name="title" placeholder="Notice Heading" className="w-full bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-sm focus:border-cyan-400 outline-none text-white font-sans" required />
                <textarea name="content" placeholder="Broadcast Body..." rows="6" className="w-full bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-sm focus:border-cyan-400 outline-none resize-none text-white font-sans" required></textarea>
                <div className="grid grid-cols-2 gap-4">
                  <select name="type" className="bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-[10px] font-black uppercase text-cyan-600 outline-none">
                    <option value="notice">Standard</option>
                    <option value="urgent">Urgent</option>
                  </select>
                  <button className="bg-cyan-600 hover:bg-cyan-500 text-white font-black py-5 rounded-3xl text-[10px] uppercase tracking-widest shadow-xl">Transmit</button>
                </div>
              </div>
            </form>

            <form onSubmit={uploadResource} className="bg-[#002129]/90 backdrop-blur-3xl border border-cyan-500/20 p-10 rounded-[2.5rem] shadow-2xl">
              <h2 className="text-cyan-400 font-black mb-10 uppercase text-[11px] tracking-[0.3em]">Archive Resource</h2>
              <div className="space-y-6">
                <div className="flex gap-2 p-1.5 bg-[#001219] rounded-2xl border border-cyan-900/30">
                  <button type="button" onClick={() => setUploadMode('file')} className={`flex-1 py-3 text-[9px] font-black tracking-widest rounded-xl transition-all ${uploadMode === 'file' ? 'bg-cyan-600 text-white' : 'text-cyan-900'}`}>FILE</button>
                  <button type="button" onClick={() => setUploadMode('link')} className={`flex-1 py-3 text-[9px] font-black tracking-widest rounded-xl transition-all ${uploadMode === 'link' ? 'bg-cyan-600 text-white' : 'text-cyan-900'}`}>LINK</button>
                </div>
                <div className="grid grid-cols-2 gap-4">
                  <select name="courseType" className="bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-[10px] font-black uppercase text-cyan-600 outline-none">
                    <option value="theory">Theory</option>
                    <option value="practical">Practical</option>
                  </select>
                  <select name="courseCode" className="bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-[10px] font-black uppercase text-cyan-600 outline-none">
                    {[...THEORY_COURSES, ...PRACTICAL_COURSES].map(c => <option key={c.code} value={c.code}>{c.code}</option>)}
                  </select>
                </div>
                {uploadMode === 'file' ? (
                  <div className="border-2 border-dashed border-cyan-900/50 rounded-3xl p-8 text-center">
                    <input ref={fileRef} type="file" className="text-[10px] text-cyan-900 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-[10px] file:bg-cyan-900/20 file:text-cyan-400 cursor-pointer" required />
                    <p className="text-[8px] text-cyan-900 mt-4 font-black uppercase tracking-widest">Max 800KB Limit</p>
                  </div>
                ) : (
                  <div className="space-y-4">
                    <input name="fileName" placeholder="Resource Name" className="w-full bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-sm text-white" required />
                    <input name="externalUrl" placeholder="Cloud URL" className="w-full bg-[#001219] border border-cyan-900/50 p-5 rounded-3xl text-sm text-white" required />
                  </div>
                )}
                <button className="w-full bg-cyan-600 hover:bg-cyan-500 text-white font-black py-5 rounded-3xl text-[10px] uppercase tracking-widest shadow-xl">Store Resource</button>
              </div>
            </form>
          </div>
        )}
      </main>

      {status && (
        <div className="fixed bottom-12 left-1/2 -translate-x-1/2 bg-cyan-500 text-[#001219] px-12 py-5 rounded-full shadow-2xl font-black text-[10px] uppercase tracking-[0.4em] z-50 animate-in fade-in zoom-in duration-300 backdrop-blur-md">
          {status}
        </div>
      )}
    </div>
  );
}