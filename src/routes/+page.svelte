<script>
	import template from '../template.txt?raw'

	let srcdoc = $state("")
	let code = $state("")

	function update() {
		srcdoc = template.replace("{html}", code)
	}
</script>

<h1>Code Sandbox</h1>

<textarea bind:value={code}></textarea>

<button onclick={update}>Run</button>

<iframe title="output" srcdoc={srcdoc} sandbox="allow-scripts"></iframe>
