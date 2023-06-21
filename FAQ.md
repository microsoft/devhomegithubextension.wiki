# How do I access my organization's private repo?

**Generating the Request**

https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/requesting-organization-approval-for-oauth-apps

Any user who has already Authorized the Dev Home GitHub Extension app as below can request access to any Organization they are part of. 
![image](https://github.com/microsoft/devhomegithubextension/assets/16733941/e24c602c-0d06-4053-9a46-a441e2fbdcf7)

The user can go to Settings>Applications (https://github.com/settings/applications) and navigate to the Dev Home GitHub Extension app.
Under "Organization access", the request can be made.
![image](https://github.com/microsoft/devhomegithubextension/assets/16733941/06565f3f-9c48-413f-af6f-cba5eab6ea47)

**Approving the Request**

The organization's settings page has an OAuth Application Policy page.
![image](https://github.com/microsoft/devhomegithubextension/assets/16733941/63c1d759-f8ac-4c61-9948-eee0857e12f1)

This shows the list of approved OAuth apps and new access requests show up here. This is only visible to the org admins.
![image](https://github.com/microsoft/devhomegithubextension/assets/16733941/fd09d1ea-f33e-4bed-b8f6-e847f868cb65)

Dev Home GitHub Extension should be granted access by the org admins. 
![image](https://github.com/microsoft/devhomegithubextension/assets/16733941/ac857eca-f225-460c-bf63-b4d9ecfa6299)

Replace _ORG_NAME_ in the link here to navigate directly to the OAuth App settings page. https://github.com/organizations/_ORG_NAME_/settings/oauth_application_policy

If you are an org admin, and this does not show up in your Org settings page, that is unexpected.  
See #[150](https://github.com/microsoft/devhomegithubextension/issues/150)