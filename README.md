# Unofficial packages for pfSense® software

As many people know already, Netgate has removed a lot of packages from official repo since pfSense® 2.3.

This repo updates some packages for newer pfSense software versions with manual procedure installs.

This is not supported by Netgate or pfSense team. Use it at your own risk.

Feedbacks and contributions are always welcome.

# Install instructions:

You can enable unoffical repo running the commands below via SSH for pfSense 2.3 or higher

2.4 version
fetch -q -o /usr/local/etc/pkg/repos/Unofficial.conf https://raw.githubusercontent.com/marcelloc/Unofficial-pfSense-packages/master/Unofficial.conf

2.5 and latter versions
fetch -q -o /usr/local/etc/pkg/repos/Unofficial.conf https://raw.githubusercontent.com/marcelloc/Unofficial-pfSense-packages/master/Unofficial_25.conf

After fetching the repo file and applying the patch described above, you will be able to see these packages under System -> Package Manager

# Steps after 2.4.4
Since 2.4.4, only official packages are listed under package manager by default.
To install unofficial/extra packages on pfSense 2.4.4 or higher, you need to apply via system patches the file 244_unofficial_packages_list.patch

# What the after 2.4.4 patch actually does

Every patch file in this repo changes one pfSense core file, /etc/inc/pkg-utils.inc, in two places:

1. The `-r {$g['product_name']}` repository restriction is removed from the pkg queries (the else branch sets `$repo_param` to an empty string), so queries are no longer limited to the official repository and also see the extra repositories enabled by the conf files above.
2. When building the package list, pfSense skips every package whose origin repository does not match the product name (`rtrim($out) != $g['product_name']` followed by `continue`). The patch comments out that `continue`, so packages installed from the Unofficial repository appear under System -> Package Manager.

In other words, the patch does not install anything by itself: it removes the official-repository-only filter pfSense applies to the package listing since 2.4.4. The same two changes ship as per-version variants (244_, 25_, 26_, 27_; the 2.7 variant reads the product name through `g_get()` instead of `$g[]`), so apply the file matching your pfSense version.

Video tutorial to enable Unofficial repo in portuguese, but easy to follow without sound
https://www.youtube.com/watch?v=NuhxsyatYAs

