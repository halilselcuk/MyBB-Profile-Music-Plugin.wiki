New templates are created when you install new themes. Plugin codes is not automatically added to the new templates. You must add plugin template codes to new templates on change theme.

## Add with Template Code Adder Feature
You can add codes easily with this feature. 
Go your plugin manager -> you can find this feature on the Profile Music Plugin's description.

## Manually Add Code
Template Code Adder feauture may be not work if your new theme not compatible with default theme. You can manually add codes.

### If you can't see profile music player on user profile: 
Go your theme's templates -> 
Find member_profile (in the Member Templates)
add this code to suitable place:
`{$profilmuzigi}`

### If you can't see profile music edit field on User CP: 
Go your theme's templates -> 
Find usercp_profile (in the User Control Panel Templates)
add this code to suitable place:
`{$profilmuzigiduzenle}`

### If you can't see profile music edit field on Mod CP: 
Go your theme's templates -> 
Find modcp_editprofile (in the Moderator Control Panel Templates)
add this code to suitable place:
`{$modprofilmuzigiduzenle}`