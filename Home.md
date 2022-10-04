# Welcome to the flangoCore wiki!

<img src="https://user-images.githubusercontent.com/48758448/193904903-573e6c1e-e9e1-4717-8f47-5832c2d2d6f4.png" height="217" width="384">

Coming next: totally not copy-pasted description from VEF wiki! I'll change it later, maybe.

## How do I use the framework itself?

First of all, you'll need to add the framework as a dependency. You do this by adding this to your mod's about.xml file:

```xml
<modDependencies>
  <li>
    <packageId>flangopink.flangoCore</packageId>
    <displayName>flangoCore</displayName>
    <!--<steamWorkshopUrl>Coming soon.</steamWorkshopUrl>-->
    <!--<downloadUrl>Coming soon.</downloadUrl>-->
  </li>
</modDependencies>
```

It is also recommended that you add in Steam this framework mod to your list of Required Items.

Then, you'll need to link the classes you want to use from your mod's XML code. Each class has a different way to use them, so we have divided this wiki into different pages explaining how to use most of them.