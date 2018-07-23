The stepped modal SaveRecoveryCodesModal is provided to give new recovery codes to the user. 

It can either be called directly, or included into another stepped modal. 

## Regenerate recovery codes

The first use case is to regenerate new recovery codes. For that, mounting the component with a clear unistore state is enough (especially the field `settings.reset2FARecoveryCodes` should be an empty object).   

## Saving predefined recovery codes 

If during a process new recovery codes are generated, and you want to display them to the user. In this case, the SaveRecoveryCodesModal can be included in the current steps, or mounted directly. To avoid the component to fetch new codes when it is mounted, the code can be given in the store field  `settings.reset2FARecoveryCodes.request.codes`, as an array of 12 elements. 