export default function CVMasterProLanding() { return ( <div className="min-h-screen bg-gradient-to-b from-black via-zinc-900 to-black text-white"> {/* Hero */} <section className="max-w-6xl mx-auto px-6 py-24 grid md:grid-cols-2 gap-12 items-center"> <div> <div className="inline-block px-4 py-2 rounded-full border border-yellow-500/40 text-yellow-300 mb-6"> Premium Digital Product </div> <h1 className="text-5xl md:text-7xl font-bold leading-tight mb-6"> CVMaster <span className="text-yellow-400">Pro</span> </h1> <p className="text-zinc-300 text-lg mb-8 leading-8"> Ultimate Career Kit — CV Templates, Portfolio Packs, Cover Letters and Interview Guides in one premium bundle. </p>

<div className="flex gap-4 flex-wrap">
        <button className="px-8 py-4 rounded-2xl bg-yellow-400 text-black font-semibold shadow-2xl">
          Buy Now - $39
        </button>
        <button className="px-8 py-4 rounded-2xl border border-zinc-600">
          Preview Pack
        </button>
      </div>

      <div className="grid grid-cols-3 gap-4 mt-10 text-center">
        <div className="p-4 rounded-3xl bg-zinc-800/50">
          <h3 className="text-2xl font-bold">50+</h3>
          <p className="text-zinc-400">CV Templates</p>
        </div>
        <div className="p-4 rounded-3xl bg-zinc-800/50">
          <h3 className="text-2xl font-bold">20+</h3>
          <p className="text-zinc-400">Portfolios</p>
        </div>
        <div className="p-4 rounded-3xl bg-zinc-800/50">
          <h3 className="text-2xl font-bold">100%</h3>
          <p className="text-zinc-400">Editable</p>
        </div>
      </div>
    </div>

    <div className="bg-zinc-900 rounded-[32px] p-8 shadow-2xl border border-zinc-800">
      <div className="grid gap-5">
        <div className="rounded-3xl bg-white text-black p-6 shadow-xl">
          <div className="text-sm mb-2">Premium Resume Template</div>
          <div className="h-40 rounded-2xl bg-zinc-100 flex items-center justify-center text-2xl font-bold">
            CV MOCKUP
          </div>
        </div>

        <div className="grid grid-cols-2 gap-5">
          <div className="rounded-3xl p-6 bg-zinc-800">
            <h3 className="text-xl font-semibold mb-3">Cover Letters</h3>
            <p className="text-zinc-400 text-sm">Professional ready-to-use templates</p>
          </div>
          <div className="rounded-3xl p-6 bg-zinc-800">
            <h3 className="text-xl font-semibold mb-3">Portfolio Kits</h3>
            <p className="text-zinc-400 text-sm">Elegant showcase designs</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Features */}
  <section className="max-w-6xl mx-auto px-6 py-20">
    <h2 className="text-4xl font-bold text-center mb-16">What’s Included</h2>

    <div className="grid md:grid-cols-3 gap-8">
      {[
        ['Career Templates','50 ATS optimized modern CV templates.'],
        ['Interview Kit','Answers, preparation sheets and scripts.'],
        ['Freelancer Pack','Portfolio + proposal documents.']
      ].map((item,i)=>(
        <div key={i} className="bg-zinc-900 p-8 rounded-[30px] border border-zinc-800 shadow-xl">
          <div className="w-14 h-14 rounded-2xl bg-yellow-400 mb-6"></div>
          <h3 className="text-2xl font-semibold mb-4">{item[0]}</h3>
          <p className="text-zinc-400 leading-7">{item[1]}</p>
        </div>
      ))}
    </div>
  </section>

  {/* Pricing */}
  <section className="max-w-6xl mx-auto px-6 py-20">
    <h2 className="text-4xl font-bold text-center mb-16">Pricing</h2>

    <div className="grid md:grid-cols-3 gap-8">
      {[
        ['Starter','$19',['10 CV Templates','Basic Pack']],
        ['Pro','$39',['Full Career Kit','Bonuses Included']],
        ['Ultimate','$69',['Everything + Updates','Premium Support']]
      ].map((plan,i)=>(
        <div key={i} className={`rounded-[32px] p-10 ${i===1 ? 'bg-yellow-400 text-black scale-105':'bg-zinc-900 border border-zinc-800'}`}>
          <h3 className="text-3xl font-bold mb-4">{plan[0]}</h3>
          <div className="text-5xl font-bold mb-8">{plan[1]}</div>
          <div className="space-y-4 mb-10">
            {plan[2].map((f,j)=><div key={j}>✓ {f}</div>)}
          </div>
          <button className={`w-full py-4 rounded-2xl font-semibold ${i===1?'bg-black text-white':'bg-yellow-400 text-black'}`}>
            Get Started
          </button>
        </div>
      ))}
    </div>
  </section>

  {/* Footer CTA */}
  <section className="py-24 px-6">
    <div className="max-w-4xl mx-auto text-center bg-zinc-900 rounded-[40px] p-16 border border-zinc-800 shadow-2xl">
      <h2 className="text-5xl font-bold mb-6">
        Land Your Dream Job Faster
      </h2>
      <p className="text-zinc-400 text-lg mb-8">
        Start selling this digital product or launch it as your own startup.
      </p>
      <button className="px-10 py-5 rounded-2xl bg-yellow-400 text-black font-bold text-lg">
        Launch Product
      </button>
    </div>
  </section>
</div>

) }
