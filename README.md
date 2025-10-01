## ID: `c51fc7d4eb`

```prolog
% requirements.pl

requirement(course).
requirement(github_account).
format(ada, ID) :- atom(ID).

environment_ready :-
    requirement(course),
    requirement(github_account),
    format(ada, 'c51fc7d4eb').
```

```bash
$ swipl
```
```prolog
?- [requirements].
true.

?- environment_ready.
true.
```

The logic holds. Proved a presence.
