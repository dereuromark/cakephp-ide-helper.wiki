Maybe those will be solved soon...

### get('Foo') on a child class
```php
// behaviors() = BehaviorRegistry class (extending ObjectRegistry which has that method)
$foo = $this->behaviors()->get('Foo');
// returns mixed instead of \App\Model\Behavior\Foo
```
I would expect the meta file to be valid, as extension allows us to use the parent's "get" method.

Here is the non-working meta file:
```php
	override(
		\Cake\ORM\BehaviorRegistry::get(0),
		map([
			'Search' => \Search\Model\Behavior\SearchBehavior::class,
		])
	);
```

PS: 
Property access works because of the CodeCompletion file:
```php
$foo = $this->behaviors()->Foo;
// Correct return type
```