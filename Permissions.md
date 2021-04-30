# Permissions

Permissions in the block_plp plugin are, - at heart - driven by the same capability system as all plugins in Moodle. However, there is some key language which is different, as there are different 'roles' within the PLP system, which do not map to actual Moodle roles by name. These roles are loosely defined, and exist in name only, but they are used to differentiate different types of users, and will be referenced in the documentation and in some areas of the plugin.

In the PLP we have the following 'roles':

For the following examples, assume we are trying to view the PLP of a user called "Test Student".

**User/Student** - This is the Moodle user whose PLP is being viewed. A user can always view their own PLP. This is ascertained by checking if the user ID of the PLP we are trying to view, matches the user ID of the currently logged in user. So in this case, "Test Student" is considered a User/Student on their own PLP. This role is not particularly referenced anywhere, as it is just a way to describe the user being viewed.

**Teacher** - A teacher in the PLP is defined as any user who has the `block_plp:view` capability, in a course context, of which "Test Student" is enrolled on. So, for example, if Test Student is enrolled on "Course A" and "Course B", and our user has a role on either of those courses which has the `block_plp:view` capability, then they are considered to be a Teacher of "Test Student" and are able to view their PLP.

**Personal Tutor** - A personal tutor in the PLP is defined as any user who has the `block_plp:view` capability on the user context of "Test Student". These are assigned specifically to user contexts and not driven through any kind of course or category role.

**PLP Manager** - A PLP manager is any user who should have special permissions to view all user's PLPs, and is defined as any user with the `block_plp:view_any` capability on the system context.

**External** - TODO


# Confidentiality

TODO
