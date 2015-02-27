Benefits of new OOP code:
* clean
* yes very clean
* module-based
* like real OOP

### 1. A class a file. 

For example, `ExampleMorph` Class should be saved in `ExampleMorph.js`

### 2. Import dependency

For example, `ExampleMorph` is a subclass of `FatherMoprh`, and it requires `CousinMorph` in some methods

```
var FatherMorph = require('/FatherMorph');
var CousinMorph = require('/CousinMorph');
```

### 3. Create Class

```
var ExampleMorph = Class.create(FatherMorph, {      // FatherMorph is the parent class
	
	initialize: function(){                     // initialize is the constructor
		this.init();                       
		this.className = 'ExampleMorph';    // define className for type comparison
	},

	init: function($super){
        	$super();                           // FatherMorph.init() will be called
                this.color = 'Black';               // define additional field
	},

        ...

})

ExampleMorph.staticField = true;                    // Static method / variable is defined outside
ExampleMorph.uber = FatherMorph.prototype;          // this line is required for backwards compatibility.
```

### 4. Export module

Export the class so that we can use the class in other js files using `require` function.

```
module.exports = ExampleMorph;
```

### 5. Update `main.js`

Add following line to main.js so that all legacy js files will have access to ExampleMorph. (for backwards compatibility)
```
global.ExampleMorph= require('./ExampleMorph');
```

### 6. Still not sure?

read this:
http://prototypejs.org/learn/class-inheritance.html