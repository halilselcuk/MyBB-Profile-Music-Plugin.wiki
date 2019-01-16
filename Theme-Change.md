When install new themes, MyBB will create new templates for new theme. But plugin codes will not be added automatically to new templates. After install or change your theme, you must add the plugin template codes to new templates.

## Add with Template Code Adder Feature
You can add codes easily with this feature. 
Go your plugin manager -> find Profile Music Plugin's description -> look Theme Change section.

## Manually Add
Template Code Adder feauture may be not work if your new theme not compatible with default theme. You can manually add codes.

### If you can't see profile music player on user profile: 
Go your theme's templates -> 
Find member_profile (in the Member Templates)
add this code to suitable place (e.g. bottom of {$usertitle}):

`{$profilmuzigi}`

### If you can't see profile music edit field on User CP: 
Go your theme's templates -> 
Find usercp_profile (in the User Control Panel Templates)
add this code to suitable place (e.g. bottom of {$customfields}):

`{$profilmuzigiduzenle}`

### If you can't see profile music edit field on Mod CP: 
Go your theme's templates -> 
Find modcp_editprofile (in the Moderator Control Panel Templates)
add this code to suitable place (e.g. bottom of {$customfields}):

`{$modprofilmuzigiduzenle}`