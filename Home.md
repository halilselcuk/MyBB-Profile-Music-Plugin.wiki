This plugin allow users to put their favorite song's link in their profile to play.

#Features:
##Multilanguage Support
For now it's only support 2 language. You can help for add other languages on transifex.com.

https://www.transifex.com/halil-selcuk/m...ic-plugin/

##User Group Permissions
You can choose which group can add profile music.

##User Permissions
You can block abusive users on Mod CP or Admin CP.

##YouTube, SoundCloud and Hotlink Sound Support
It's can show YouTube videos, SoundCloud sounds and hotlink sound files. Each players using HTML5.

##Customizing
###Plugin Settings:
It's have 6 settings. You can activate autoplay feature, change SoundCloud API parameters, disable verifiers, SoundCloud, YouTube, hotlink sounds.
###Templates:
You can customize YouTube player, HTML5 player, profile music update fields. This templates can be find with prefix profilmuzigiek_ in Global Templates.

##Verifiers
This feature checks whether the user's link is correct and reachable. Show warning message to user if link is not incorrect or cannot reachable. SoundCloud and YouTube links are verifiying with oEmbed, but hotlink sound links are verifiying with audio tag which kind of MIME type.


# Demo:
http://demomybb.tk

# Installion
Upload files to your MyBB root -> go your plugin manager -> Install & Activate: Profile Music Plugin.


## Update 1.6.5.2 to 1.7:
Upload new files -> open your Admin CP -> you will see update message -> run update.



# Potential Problems
## Profile musics not showing on the profiles
If player not showing on profile add this code to member_profile template.
Code:
{$profilmuzigi}

## Invalid Errors
Remote connections may be disabled by your provider. Try disable verifiers and SoundCloud settings.



[MyBB Mods Page](http://community.mybb.com/mods.php?action=view&pid=75)

[Support Page](http://halilselcuk.blogspot.com/2016/07/mybb-profile-music-plugin.html)

[Türkçe Bilgilendirme ve Yardım](https://halilselcuk.blogspot.com.tr/2016/07/mybb-profil-muzigi-eklentisi.html)

Thanks for the help to brother. :)

Apologize for my bad English grammar. I hope it is understandable.