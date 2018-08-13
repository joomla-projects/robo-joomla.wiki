1) Create a directory in src/Task/Dog
2) Create a Task.php in the directory
```php

namespace JoomlaRobo\Task\Dog;

trait Tasks
{
    /**
     * Do something
     *
     * @param  string $parameter
     *
     * @return JoomlaRobo\Task\Dog
     */
    protected function taskDoSomething($parameter)
    {
        return $this->task(DogDoSomething::class, $parameter);
    }
}
```

3) Create a file DogDoSomething.php
```php

namespace JoomlaRobo\Task\Test;

/**
 * Fun with a Dog 
 *
 * @since 0.1.0
 */
class DogDoSomething extends JoomlaTask
{
	/**
	 * Do Something
	 */
	public function run()
	{
		$this->printTaskInfo('We are doing something');
		// Execute the task
		$this->collectionBuilder()->taskExec()->run();
	}
}

```
