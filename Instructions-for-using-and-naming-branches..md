So this rules is pretty short and understandable (I hope):
* **[master]** branch contains "production" version of app that located on "production" site. Branch is <ins> protected</ins> from occasional merges 
* **[dev]** branch contains main version of developing app and all branches must be merged here before it will be merged in master.
* For features use **[feature/`<little-title-of-feature>`]**
* For bugfixes use **[bugfix/`<little-title-of-bugfix>`]** 
* For global changes and improvements use **[global/`<little-title-of-global-change>`]** (**Little hint**: ***global*** means not so big or so important modification, but changing and refactoring of <ins>existing</ins> materials).