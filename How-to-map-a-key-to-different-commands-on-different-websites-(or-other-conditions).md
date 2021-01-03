Since v1.88.0, Vimium supports a much more powerful `runKey` command and a special directive of `env`, and then users may trigger different commands with a same key, on different websites or for different active elements in current page.

* `env` is to declare a group of conditions (as an "environments"), and its syntax is `env <name> condition1="..." condition2="..."`
  * `name` can be any string if only it has no white space characters
  * on v1.88.0, there're 2 supported conditions: `host` and `element`
  * the usage of `host` condition is just like URL patterns of exclusion rules, while when it's a RegExp, it must start with `^`
    * just a tip: for `about:blank` or similar iframes, use a URL of the whole tab instead (so do exclusion patterns)
  * the value of `element` can be a [basic CSS selector](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors#Types_of_selectors) (no space, `>` or `~`, but `,` is accepted), like a tag name / class name / id / class+attr.
* then `runKey` mainly has two options: `expect` and `keys`
  * `expect` can be a dict mapping environment names to keys, or an array of `{"env":"...","keys":"..."}`
  * if an environment matches a current situations, then use its corresponding `keys` and the count received by `runKeys` to trigger another `map` rule
  * if no environments match, then trigger the `keys` option of `runKey` itself

Here's an example of mappings, which is used to move caret on `input`, `<textarea>` or `<select>` smartly:
```
env input element="input"
env select element="select"
# env textarea element="textarea"

map <c-j:i> runKey expect={"input":"<v-j1>","select":"<v-j2>"} keys="<v-j0>"
map <c-k:i> runKey expect=[{"env":"input","keys":"<v-k1>"},{"env":"select","keys":"<v-k2>"}] keys="<v-k0>"
map <v-j0> editText run="move,forward,line"
map <v-k0> editText run="move,backward,line"
map <v-j1> editText run="move,forward,character"
map <v-k1> editText run="move,backward,character"
map <v-j2> scrollSelect
map <v-k2> scrollSelect dir=-1
```

Note: `<v-***>` is also a new syntax since v1.88.0. It focuses on declaring a "fake" composed key to use in `mapkey` and `runKey`, and can improve the performance of looking up keys slightly.