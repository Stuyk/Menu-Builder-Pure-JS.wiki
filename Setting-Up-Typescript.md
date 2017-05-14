### Setting Up Typescript for GTANetwork

Eraknelo released some Typescript files which is what Menu Builder uses.

So here's a link to that:
[Typescript Definition Files](https://forum.gtanet.work/index.php?threads/typescript-definition-files.1010/)

---

In Visual Studio:

![](http://i.imgur.com/MEcbzGr.png)

---

![](http://i.imgur.com/NDkkfhG.png)

---

![](http://i.imgur.com/UOIMaHN.png)

---

Install the typescript files.

---

![](http://i.imgur.com/vOLXlpY.png)

---

![](http://i.imgur.com/f9VlO3f.png)

---

Once you have it installed and have created a new typescript file. [Take a look at the basic types.](https://www.typescriptlang.org/docs/handbook/basic-types.html)

---

After that, setup your tsconfig.json file in your project.

```
{
  "compilerOptions": {
    "alwaysStrict": true,
    "noImplicitAny": false,
    "noEmitOnError": true,
    "removeComments": false,
    "sourceMap": false,
    "target": "es6",
    "module": "commonjs"
  },
  "compileOnSave": true
}
```

### Whenever you save your typeScript file it automatically compiles and ports it to javascript. So add all typescript files names as javascript files in your meta.

##### So if you want to use Menu Builder, you probably need to compile it and add it to your meta. ;)

```
  <script src="clientside/resources/menu_builder.js" type="client" lang="javascript" />
```