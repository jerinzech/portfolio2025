<script>
	const linkClass =
		'inline-block px-2 py-1 rounded-[7px] text-gray-300 bg-transparent transition-all duration-300 ease-out hover:bg-[#F0EEE9] hover:text-black hover:-translate-y-0.5 hover:shadow-[0_10px_20px_rgba(240,238,233,0.2)]';
</script>

<div class="relative flex h-full w-full flex-col items-center justify-center">
	<img
		src="/grenoblewatercolor2.jpg"
		alt="Grenoble watercolor"
		class="lazyload-image m-5 w-[480px] max-w-[calc(100%-2.5rem)] rounded-xl border-x-neutral-400 lg:m-8 lg:w-[850px]"
	/>

	<div
		class="CFHomepage-text h-min w-4/5 flex-row items-center text-justify font-['Alexandria'] text-[15px] font-extralight tracking-[-0.04em] md:w-2/3 lg:w-[calc(100%*7/12)] lg:text-[20px]"
	>
		<p>
			<span class="mr-[7px] text-[16px] font-bold lg:text-[22px]">Hey!! </span>
			<span class="mr-[4px] text-[16px] lg:text-[20px]">I'm </span>
			<span class="peer font-extrabold">
				<a
					href="#top"
					onclick={(e) => e.preventDefault()}
					class="peer inline-block rounded-[7px] bg-transparent text-gray-300 transition-all duration-300 ease-out hover:text-white"
				>
					Jerin James
				</a>
			</span>

			<img
				src="/jerinwatercolor.png"
				alt="Jerin James portrait"
				class="pointer-events-none invisible absolute top-100 right-30 z-20 h-auto w-100 translate-x-1 translate-y-1 scale-95 rounded-lg object-cover opacity-0 shadow-2xl transition-all duration-500 ease-[cubic-bezier(0.34,1.56,0.64,1)] lg:peer-hover:visible lg:peer-hover:translate-x-0 lg:peer-hover:translate-y-0 lg:peer-hover:scale-100 lg:peer-hover:opacity-100"
			/>.
		</p>

		<br />

		<p>
			I am a <span class="font-extrabold">visual storyteller</span> and
			<span class="font-extrabold">strategist</span> based in
			<span class="font-extrabold">Grenoble, France</span>, currently pursuing an
			<span class="font-extrabold">MSc in Managing with Data and Artificial Intelligence</span> .
		</p>

		<br />

		<p>
			As an aspiring <span class="font-extrabold">Product Manager</span> and
			<span class="font-extrabold">Data Strategist</span>, I bridge the gap between technical AI
			concepts and tangible business value . My focus is on leveraging Data Analytics and Artificial
			Intelligence to build user - centric intelligent systems .
		</p>

		<br />

		<p>
			Here's my
			<span class="font-extrabold">
				<a
					href="https://www.linkedin.com/in/jerinzjames/"
					target="_blank"
					rel="noopener noreferrer"
					class={linkClass}
				>
					LinkedIn
				</a>
			</span>,
			<span class="font-extrabold">
				<a
					href="https://github.com/jerinzech"
					target="_blank"
					rel="noopener noreferrer"
					class={linkClass}
				>
					Github
				</a>
			</span>,
			<span class="font-extrabold">
				<a href="/resume.pdf" target="_blank" rel="noopener noreferrer" class={linkClass}>
					Resume
				</a>
			</span>
			and
			<span class="font-extrabold">
				<a
					href="https://photos.app.goo.gl/yHzx75hVmGATTPnv7"
					target="_blank"
					rel="noopener noreferrer"
					class={linkClass}
				>
					Gallery
				</a>
			</span> .
		</p>
	</div>
</div>
