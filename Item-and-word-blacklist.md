## Item blacklist
You can specify a list of Materials that users should not be able to edit. Check [this list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) to make sure you spell the item names correctly.

Example `config.yml`:
```yaml
BlackListID:
 - BOOK
 - WRITABLE_BOOK
 - CAKE
```
Users with the `sr.blacklist` permission won't be affected by the blacklist. 

You can also use Material specific permissions (`sr.blacklist.<MATERIAL>` ). For example, users with the `sr.blacklist.cake` permission will be able to edit cakes even if the item is blacklisted.
## Word blacklist
The plugin has also a blacklist of the words that should not be allowed in names/lores. Like with the item blacklist, users with `sr.blacklist` permission will be excluded of this check.

Example `config.yml`:
```yaml
BlackList:
 - 'admins suck'
 - 'random string'
```
The list is case insensitive, and spaces/special characters are excluded. For example `A.d.M-i.n.s-s-u.c.k` would also be banned. Despite this, to tell the truth, the check is not very _intelligent_, if you would like to see this feature improved, please let me know.