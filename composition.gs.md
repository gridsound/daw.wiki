``` javascript
{
	id: "6313f4d6-1298-4ce2-a076-391b3dc12839",
	savedAt: 11215454481, // (timestamp in seconds)
	name: "My first composition",
	bpm: 120,
	stepsPerBeat: 4,
	beatsPerMeasure: 4,
	patterns: {
		"as75sdf5swf": { type: "buffer", name: "Drumloop", duration: 4, filename: "drumloop.wav" },
		"as546v30546": { type: "buffer", name: "Vocal", duration: 4, filename: "vocal.wav" },
		"as15ergt534": { type: "keys", name: "Melody", duration: 12, synth: "pa720weygyw", keys: "ky8774a81sw" },
	},
	synths: {
		"pa720weygyw": {
			name: "Synth",
			oscillators: {
				"osc045dfs56": { type: "triangle", gain: 1, pan: 0, detune: 0 },
				"osc54165488": { type: "square", gain: 1, pan: .3, detune: -50 },
				"osc1ew8qe11": { type: "sine", gain: 1, pan: -.6, detune: 50 }
			}
		}
	},
	keys: {
		"ky8774a81sw": {
			"0": { when: 0, duration: .25, gain: 1, pan: 1, key: 48, selected: true },
			"1": { when: 4, duration: 2, gain: .8, pan: -1, key: 49 },
			"2": { when: 8, duration: 4, gain: .2, pan: 0, key: 50, rightLink: "3" },
			"3": { when: 12, duration: 1, gain: .8, pan: 0, key: 48, leftLink: "2", rightLink: "4" },
			"4": { when: 13, duration: 3, gain: .8, pan: 0, key: 48, leftLink: "3" }
		}
	},
	drums: { // data for the future step-sequencer
		"dr581d499xs": {
			"dr7687d3564": { order: 0, name: "Kick",  steps: "x---x---x---x---" },
			"dr431571c81": { order: 1, name: "Clap",  steps: "-x----x----x--x-" },
			"dr612bd7632": { order: 2, name: "Hihat", steps: "x-x-x-x-x-x-x-x-" },
			"dr1d9d1d659": { order: 3, name: "Snare", steps: "x-------x-------" }
		}
	},
	tracks: {
		"tr54dfafdf4": { order: 0, name: "drum",  toggle: false },
		"tr22e44fqw9": { order: 1, name: "vocal", toggle: true },
		"tr43r53as5f": { order: 2, name: "keys",  toggle: true },
	},
	blocks: {
		"bl87a4s5da": { pattern: "as75sdf5swf", track: "tr54dfafdf4", when: 0, offset: 0, duration:  4 },
		"bl121as15s": { pattern: "as75sdf5swf", track: "tr54dfafdf4", when: 4, offset: 0, duration:  4 },
		"bl04w8qd8w": { pattern: "as75sdf5swf", track: "tr54dfafdf4", when: 8, offset: 0, duration:  4 },
		"bl842384r2": { pattern: "as546v30546", track: "tr22e44fqw9", when: 4, offset: 0, duration:  4 },
		"bl5f01e1fw": { pattern: "as546v30546", track: "tr22e44fqw9", when: 8, offset: 0, duration:  4 },
		"bl000df4as": { pattern: "as15ergt534", track: "tr43r53as5f", when: 0, offset: 0, duration: 12 },
	}
}
```