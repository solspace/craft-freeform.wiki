Perhaps one of the most common types of questions we receive are about confusion with Freeform Lite vs Freeform Pro and some of the clumsiness about the way things are. This document will hopefully explain why things are the way they are.

To be clear, we don't have much of a choice in the way things are currently handled, so there will be some **temporary** awkward and clumsy parts with Freeform until Craft makes the _Edition toggling_ feature available, which might not be until a couple months after the April 4th launch we've been told.

## Why 2 different plugins?

In Craft 2.x, Freeform 1.x was available as 2 editions: _Lite_ ($99) and _Pro_ ($169). It only showed up in your install as 1 plugin, whether you wanted _Lite_ or _Pro_. This was neat and tidy, and worked great.

In Craft 3.x, plugins need to be available through the Plugin Store, which means they need to adhere to a specific set of rules and options. While this is an excellent feature for Craft 3, it puts us in a hard spot. Craft has mentioned they will eventually include an "Edition" toggling feature, which will allow users to toggle between editions of a single plugin, exactly like how Craft 2.x edition toggling worked. However, it's not ready yet for plugins, and may not be ready until May or June, 2018. Once it is available, Freeform will be switched to that, and you'll be able to enjoy the robust and smooth feeling of that. Until then, we're **temporarily** stuck with what is available to us.

Consider this:

1. If we offer Freeform _Lite_ for $99, and Freeform _Pro_ for $169, each as their own complete packages, that might work for most customers, but what happens if someone starts out with _Lite_, and wishes to switch to _Pro_? There's nothing that can be done here as no "switch" functionality exists in Craft Plugin Store yet. So a customer would have to contact us to receive a discount on _Pro_ to make it cost $70 (the difference) to switch instead of paying more than they should, then uninstall _Lite_ (losing their data), and then install _Pro_ and restart.
2. If we offer Freeform _Lite_ for $99, and Freeform _Pro_ for $70, but dependant on having Freeform Lite installed/purchased ($99 + $70 = $169), users can purchase _Lite_ and later switch to (or try out) _Pro_ for the difference in price by ALSO installing/purchasing _Pro_. The **temporary** downside is that customers that immediately want _Pro_, can't just buy _Pro_ and be done. They need to buy and install _Lite_, then buy and install _Pro_. The other **temporary** downside is that if you're using _Pro_, you'll need to update Freeform twice each time there's an update (once for _Lite_ and once for _Pro_).

The lesser of these 2 evils seems to be #2, so that's the option we went with. And just remember, this is **temporary**, and eventually everything will be switched over to _Edition_ toggling.

## Why is Freeform Lite more expensive than Freeform Pro?

It's not. Freeform _Lite_ is $99, and Freeform _Pro_ is $159. It will appear to you at first glance as Freeform _Pro_ only costing $70, but _Pro_ requires _Lite_ to be installed and purchased FIRST in order to work (so $99 + $70 = $169). If it helps, think of _Pro_ as being an add-on feature pack to _Lite_. When _Editions_ toggling is added by Craft, this will all be cleaned up.

## Why does Freeform Lite only have settings, and not Freeform Pro?

Think of _Pro_ as an add-on feature pack to _Lite_. When you purchase _Lite_ and _Pro_, you get **Freeform Pro**, but the main components are all still based out of the **Freeform Lite** plugin install. When _Editions_ toggling is added by Craft, this will all be cleaned up.

## I have to update 2 plugins when I have Freeform Pro?

Since Freeform _Pro_ requires you to have _Lite_ installed, you actually have 2 plugins, and both of them need to be updated as updates are made to them. Technically speaking, it's very possible that sometimes an update may only need to occur in _Lite_ OR _Pro_ plugins, but then it would be a bit confusing if, for example, you have Freeform Lite 2.0.6 and Freeform Pro 2.0.3 installed, and those are both "the latest versions". So, we made the decision that regardless of whether or not both plugin packages are affected, we will coordinate version increments on both plugin packages so they are always in sync. When _Editions_ toggling is added by Craft, this will all be cleaned up.

## How come I see Freeform Pro duplicated in Craft Updates area?

Freeform was built in a way that allows the Freeform _Pro_ edition (plugin package), when installed, to overwrite all instances of _Freeform Lite_ with _Freeform Pro_. This works beautifully and makes it obvious which edition you have. However, the one downside here is that it overwrites the _Freeform Lite_ heading on the Craft Updates area as well, so you end up seeing _Freeform Pro_ twice in the list (along with matching change logs - see above), and it seems like it's showing as a duplicate. However, one of them is actually Freeform _Lite_. In order to update Freeform successfully, you should update both of these together.