All it takes to create a bracket is this:

```php
use BracketGenerator\Bracket;
echo Bracket::create(8);
```

And what will you end up with after this? Take a look:

![Empty bracket for 8 participants](https://image.prntscr.com/image/V95bQ0atR8GGymk_s4_fng.png)

It looks a bit empty so you can fill it up very easily - let's start from the beginning:

```php
use BracketGenerator\Bracket;

$bracket = Bracket::create(8);
$bracket->fillByParticipantList([
	[ 'Participant 1', 0 ],
	[ 'Participant 2', 0 ],
	[ 'Participant 3', 0 ],
	[ 'Participant 4', 0 ],
	[ 'Participant 5', 0 ],
	[ 'Participant 6', 0 ],
	[ 'Participant 7', 0 ],
	[ 'Participant 8', 0 ],
]);

echo $bracket;
```

And that gives us:

![Filled bracket for 8 participants](https://image.prntscr.com/image/qzV6ch6sRJGeWKVjPJuvLw.png)

Please remember that the bracket visuals are completly customizable. This is just an example.