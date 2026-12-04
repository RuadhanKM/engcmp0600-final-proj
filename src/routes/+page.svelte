<script>
    import Untitled from '../lib/assets/Untitled.gif'
    import one from '../lib/assets/1.png'
    import two from '../lib/assets/2.png'
    import Section from "../components/Section.svelte";
    
</script>
<div class="font-comic bg-white">
    <div class="fixed top-0 inset-x-0 z-40 h-12 backdrop-blur-xs backdrop-invert shadow pointer-events-none"></div>

    <nav class="flex justify-between fixed animate-[rainbow-hue_6s_linear_infinite] font-bold mix-blend-difference w-full top-0 z-50 py-3 px-32">
        <a href="#hero">Hero</a>
        <a href="#studies">Studies</a>
        <a href="#hobbies">Hobbies</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>

    <Section class="bg-[url('src/lib/assets/favicon.png')] bg-size-[auto_100%] bg-left bg-no-repeat" id="hero" index='0'>
        <div class="w-full h-full flex bg-[linear-gradient(to_right,rgba(30,58,138,0.85),rgba(59,130,246,0.4))] text-amber-50 py-72 px-20">
            <h1 class="text-8xl self-end">Welcome to Ruadhan's portfolio</h1>
        </div>
    </Section>
    <Section id="studies" index="2" class="bg-linear-to-l from-red-400 to-red-200 py-40 px-60 flex flex-col">
        <h1 class="text-6xl w-250 text-white text-end self-end">
            I study Computer Science at the University of Pittsburgh
        </h1>
        <div class="flex flex-col text-white text-2xl">
            <span class="text-emerald-900 text-3xl">Math</span>
            <div class='ml-40 flex flex-col'>
                <span>Calc 1</span>
                <span>Calc 2</span>
                <span>Calc 3</span>
                <span>Linear Algebra</span>
                <span>Intro to Statistics</span>
            </div>
            <span class="text-fuchsia-900 text-3xl">Computer Science</span>
            <div class='ml-40 flex flex-col'>
                <span>Data structures and algoritms 1</span>
                <span>Data structures and algoritms 2</span>
                <span>Foundations in Machine Learning</span>
                <span>Assembly Language and Computer Organization</span>
                <span>Discrete Structures</span>
            </div>
        </div>
    </Section>
    <Section id="hobbies" index="3" class="bg-linear-90 from-fuchsia-300 to-fuchsia-100 text-white py-50 px-80">
        <h1 class="text-5xl">I like to make music</h1>
        <h2 class="text-3xl mx-5 mb-40">And code projects</h2>
        <div class="h-100 w-full flex justify-between">
            <img src={Untitled} alt="a gif of pro q 4" class="h-full aspect-square"/> 
            <div>
                <span class="absolute">Software Rasterizer project I made in JS. Click me to interact!</span>
                <iframe title="rasterizer demo" src="https://ruadhankm.github.io/JS-Rasterizer/" width="600" height="400"></iframe>
            </div>
        </div>
    </Section>
    <Section id="projects" index="4" class="bg-linear-90 from-lime-50 to-lime-200 p-50">
        <h1 class="text-4xl">Projects in Technical Writing</h1>
        <div class="w-full h-100 flex justify-around">
            <img src={one} alt="project one"/>
            <img src={two} alt="project two"/>
        </div>
    </Section>
    <Section id="contact" index="5" class="bg-black items-center justify-center">
        <div class="w-140 h-180 bg-white rounded-sm flex flex-col p-14 text-black">
            <div class="text-3xl font-bold mb-5">Contact</div>
            <div class="text-xl">
                <a class="underline" href='mailto:@ruk81@pitt.edu'>ruk81@pitt.edu</a>
            </div>
        </div>
    </Section>
</div>