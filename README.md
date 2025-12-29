import React, { useEffect, useState, useRef } from 'react'
import './index.css'

// === ScrollSection Component ===
const ScrollSection = ({ children, delay = 0 }: { children: React.ReactNode, delay?: number }) => {
  const [visible, setVisible] = useState(false)
  const ref = useRef<HTMLDivElement>(null)
  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { if (entry.isIntersecting) setTimeout(() => setVisible(true), delay) },
      { threshold: 0.3 }
    )
    if (ref.current) observer.observe(ref.current)
    return () => observer.disconnect()
  }, [delay])
  return (
    <div ref={ref} className={`transition-all duration-1000 ${visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-20'}`}>
      {visible && children}
    </div>
  )
}

// === SorrySection ===
const SorrySection = () => <h1 className="text-8xl text-gradient-love">Sorry</h1>

// === SorryJanSection ===
const SorryJanSection = () => <h2 className="text-6xl text-gradient-love">I am sorry Jan</h2>

// === CryingEmojiSection ===
const CryingEmojiSection = () => <p>😢😢😢</p>

// === ILoveYouSection ===
const ILoveYouSection = () => <h2 className="text-6xl text-gradient-love">I Love You</h2>

// === BengaliLoveSection ===
const BengaliLoveSection = () => <h2 className="text-5xl text-gradient-love">Sona tomake khub valobasi</h2>

// === HundredSorrySection ===
const HundredSorrySection = () => <p>Sorry Sorry Sorry...</p>

// === FinalMessageSection ===
const FinalMessageSection = () => <h2>Forever and always yours...</h2>

// === Main Page ===
const App = () => {
  return (
    <main className="bg-background min-h-screen overflow-x-hidden">
      <section className="min-h-screen flex items-center justify-center"><SorrySection /></section>
      <ScrollSection><SorryJanSection /></ScrollSection>
      <ScrollSection delay={200}><CryingEmojiSection /></ScrollSection>
      <ScrollSection delay={100}><ILoveYouSection /></ScrollSection>
      <ScrollSection delay={150}><BengaliLoveSection /></ScrollSection>
      <ScrollSection delay={100}><HundredSorrySection /></ScrollSection>
      <ScrollSection delay={200}><FinalMessageSection /></ScrollSection>
    </main>
  )
}

export default App
