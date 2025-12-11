import { useState } from "react";

// Simple mock authentication
function SignIn({ onSignIn }) {
  const [username, setUsername] = useState("");
  return (
    <div className="flex flex-col items-center p-6 gap-4">
      <h1 className="text-2xl font-bold">Sign In</h1>
      <input
        className="border p-2 rounded-xl"
        placeholder="Username"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />
      <button
        className="bg-blue-500 text-white px-4 py-2 rounded-xl"
        onClick={() => onSignIn(username)}
      >
        Enter
      </button>
    </div>
  );
}

function GameCard({ title, description, link }) {
  return (
    <div className="border rounded-2xl p-4 shadow-md hover:shadow-lg transition">
      <h2 className="text-xl font-bold">{title}</h2>
      <p className="text-sm mt-2">{description}</p>
      {link && (
        <a href={link} target="_blank" className="mt-3 inline-block bg-blue-600 text-white px-3 py-1 rounded-xl">Play / Official Site</a>
      )
    </div>
  );
}

import { motion } from "framer-motion";

function HomeMenu({ onEnter }) {
  return (
    <div className="flex flex-col items-center text-center p-10 gap-6">
      <motion.h1 initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="text-4xl font-bold">
        Gaming Hub
      </motion.h1>
      <motion.p initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.3 }} className="text-lg max-w-md">
        Your collection of strategy, sports, and action games—all in one place.
      </motion.p>
      <motion.button whileHover={{ scale: 1.1 }} whileTap={{ scale: 0.95 }} onClick={onEnter} className="bg-purple-600 text-white px-6 py-3 rounded-2xl text-xl shadow-lg">
        Enter
      </motion.button>
    </div>
  );
}

export default function App() {
  const [user, setUser] = useState(null);
  const [enter, setEnter] = useState(false);] = useState(null);

  const games = [
        { title: "Clash Royale", description: "Battle in real-time with cards and strategy.", link: "https://supercell.com/en/games/clashroyale/" },
        { title: "NBA 2K", description: "Realistic basketball simulation with teams and players.", link: "https://nba.2k.com" },
        { title: "Madden NFL", description: "American football with strategy and team management.", link: "https://www.ea.com/games/madden-nfl" },
        { title: "FIFA Soccer", description: "Real-world soccer teams and tournaments.", link: "https://www.ea.com/games/fifa" },
    { title: "Clash Royale", description: "Battle in real-time with cards and strategy.", link: "https://supercell.com/en/games/clashroyale/" },
    { title: "Clash Royale", description: "Battle in real‑time with cards and strategy." },
    { title: "Minecraft", description: "Build, explore, and survive in block worlds." },
    { title: "Roblox", description: "Play millions of community-made games." },
    { title: "Fortnite", description: "Battle royale and creative modes." }
  ];

  if (!enter) return <HomeMenu onEnter={() => setEnter(true)} />;
  if (!user) return <SignIn onSignIn={setUser} />;

  return (
    <div className="p-6">
      <h1 className="text-3xl font-bold mb-4">Welcome, {user}!</h1>
      <h2 className="text-2xl font-semibold mb-4">Game Library</h2>
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        {games.map((g) => (
          <GameCard key={g.title} title={g.title} description={g.description} link={g.link} />
        ))}
      </div>
    </div>
  );
}
