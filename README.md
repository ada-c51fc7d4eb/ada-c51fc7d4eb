## ID: `c51fc7d4eb`

```prolog
% requirements.pl

requirement(edsml).
requirement(github_account).
format(ada, ID) :- atom(ID).

environment_ready :-
    requirement(edsml),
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

---

**The logic holds. Proved a presence.**  
<!-- Hover for identity -->
<sub><a href="https://github.com/alyenup" title="It’s me, alyenup."><code>whoami</code></a></sub>
