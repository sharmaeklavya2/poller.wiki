I have fully type annotated all code according to PEP-484.
I have also included relevant stubs for django.
It was a good exercise. I learned many things about python and django in the process.

## `str` vs `six.text_type`

Handling string data was one of the main challenges.
I didn't have to deal with binary data, so `bytes` is out of question.
There are 2 types of text in my code - `str` and `six.text_type`.
In python 3 both are the same but in python 2, `six.text_type` is unicode.

First I had to find out what are the types returned by functions in the standard library and django.
This is easy. Just open django's interactive shell and use `type` to find out the type of anything.

For e.g., `CharField` and `TextField` in django both return `text_type`.
`argparse` expects its arguments to be `str`s.
`json.dumps` and `read`ing file objects returns `str`s.

The main problem was however deciding what type to use for functions I write.
This is difficult because it is difficult to predict what I'll pass into my functions and
where will my functions' return values be used.
For e.g., suppose I decide to use `text_type` as the key type of a `dict`.
This doesn't seem to give any problems now.
But later if I pass it to a function like this: `func(**d)`, I will get errors in python 2.
I'll also get errors if I pass it to a standard library function which expects a `dict` with `str` as keys
(this is harder to anticipate, since I generally don't know the types of standard library functions before using them).
Reverting keys to `str` might break other functions since I have assumed that keys are `text_type` while writing them.

Unfortunately I'm still unsure whether I have handled the `str` vs `unicode` issue correctly.
mypy doesn't report any errors but I think a thorough review is still needed.

### `force`ing strings

At some places I have to convert string types to prevent runtime errors and mypy errors.
The code for this is in `lib/textutil.py`. I have made functions `force_text`, `force_str` and `force_bytes`.

* `force_text` converts the string passed to it to `six.text_type`.
* `force_str` converts the string passed to it to `str`.
* `force_bytes` converts the string passed to it to `six.binary_type`.

This is done using `isinstance` checks and calls to `encode`/`decode` where appropriate.

## Type annotating models.py

To make my models work with mypy, I had to use a stub file main/models.pyi.
To add a stub file, I had to shift non-class code from models.py to other files because
if a stub is present, either models.py will not be type checked or the stub will not be used.
To add attributes like `objects` to my models, fields like `option_set` in `Question`, I had to use a stub file.

I tried to annotate models.py in such a way that I don't need a stub file,
but when I tried that either mypy check fails or django tests fail for unknown reasons.

## Making stubs

This took a long time because:

* Some parts of django are too complex and it took a lot of effort to understand them well enough to make stubs for them.
* So many stubs were needed! Stubs account for around 25% of my non-test code.

For many classes and functions, reading the docs gave straight answers to my questions.
But some classes are either very dynamic or use a lot of other classes (and sometimes metaclasses)
or use hard-to-understand python constructs.

For e.g. I type annotated all fields like `CharField`, `IntegerField`, etc. as functions when actually they are classes.

I made a generic version of `QuerySet` and `Manager`.
I initially used `ModelT = TypeVar('ModelT', Model)` as the type parameter for them, but that didn't work.
Perhaps we can't pass a subclass of the restricted types in `TypeVar`.

I changed it to `ModelT = TypeVar('ModelT', bound=Model)` and it worked.
To test this I also type-checked `a = None # type: QuerySet[int]` and I got an error message:  
```
Type argument "builtins.int" of "QuerySet" must be a subtype of "django.db.models.Model"
```

I also had to give up on accuracy of my stubs.
Some of the stubs are slightly incorrect and at some places I have used `Any` even though I could have done better.

## Using subclasses of `int` to annotate id fields

I have subclassed `int` to make classes `QuestionId`, `OptionId`, `ChoiceId`.
I have annotated `Question.id` and `Option.question_id` to be of type `QuestionId`,
`Option.id` and `Choice.option_id` to be of type `OptionId`, etc.
This will have the benefit that one cannot accidentally mix different types of id values.
I discovered this idea on my own, but I later found out that some others have thought of it before
(https://github.com/python/mypy/issues/1284).