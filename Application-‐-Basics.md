
```js
src/data/topics/<section>/<subsection>/<topic>/content.md

CodeTrove\src\data\navigation.js
// Default to src/data/topics/
const tree = [
  {
	key: 'languages', // UI-Fragment-Path: /#/content/tree/languages
	label: 'Programming Languages', // UI-Label
	//  Set contentKey only when a second UI route intentionally reuses a page stored elsewhere.
	contentKey: 'languages', // UI-MdFile-Path: src/data/topics/languages
	children: [
		{
			key: 'java',
			label: 'Java',
			data: 'content.md',
			children: [
				{
				key: 'core', label: 'Core',
				children: [
					{ 
						key: 'oop', 
						label: 'Object-Oriented Programming',
						data: 'content.md',
						children: [
							{
							key: 'class-object',
							label: 'Class & Object',
							contentKey: 'languages/java/core/oop/class-object'
							},
							{ key: 'interface-abstract-class', label: 'Interface & Abstract Class', contentKey: 'languages/java/core/oop/interface-abstract-class' },
						],
						pages: { 
						'encapsulation': 'Encapsulation (Data Hiding)',
						'inheritance': 'Inheritance (Code Reuse)',
						'abstraction': 'Abstraction (Hiding Complexity)', 'polymorphism': 'Polymorphism (Many Forms)'
						}
					},
          //{ key: 'language-basics', label: 'Language Basics', pages: {'generics': 'Generics', 'collections': 'Collections', 'exceptions': 'Exceptions', 'optional': {label: 'Optional', contentKey: 'java/optional'}, 'records': {label: 'Records', contentKey: 'java/records'}, 'streams': {label: 'Streams', contentKey: 'java/streams'}} },
					{
						key: 'language-basics',
						label: 'Language Basics',
						pages: {
							'generics': 'Generics',
							'collections': 'Collections',
							'exceptions': 'Exceptions',
							'optional': 'Optional', //'optional': {label: 'Optional', contentKey: 'java/optional'},
							'records': 'Records', // 'records': {label: 'Records', contentKey: 'java/records'}
							'streams': 'Streams' // 'streams': {label: 'Streams', contentKey: 'java/streams'}
						}
					},
          
				]},
        
		{ key: 'advanced', label: 'Advanced', children: [
          { key: 'performance', label: 'Performance', pages: {'profiling': 'Profiling', 'heap-dumps': 'Heap Dumps', 'thread-dumps': 'Thread Dumps', 'performance-tuning': 'Performance Tuning'} },
          { key: 'modern-java', label: 'Modern Java', pages: {'functional-programming': 'Functional Programming', 'virtual-threads': 'Virtual Threads', 'pattern-matching': 'Pattern Matching', 'sealed-classes': 'Sealed Classes'} },
        ]},
      ]},
	]
  },
  {
  
  }
];
```

`Optional` and `Streams` are corrected but record uses `http://localhost:5173/#/content/tree/languages/java/core/language-basics/records` and 

```cmd
This navigation entry reuses the existing detailed guide rather than maintaining a duplicate:

[Open the Java Records guide](http://localhost:5173/#/content/java/records)

Choose a normal class when the type needs mutable state, inheritance, or behavior beyond a value-oriented data carrier. Mutable objects inside record components are not made immutable automatically.
```

----
