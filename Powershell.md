# Active Directory Management

## Move-ADObject

This command will move an AD object specified in ``--Identity`` to the OU specified in ``--TargetPath``. You can use either distinguished names or GUID's. To get those use the Get-AD commands.

## Revove-ADObject

This command will delete an object that isn't protected from accidental deletion. Use ``--Identity`` with a distinguished name or GUID to specify the object you want to delete.

## New-ADOrganizeationalUnit

Creates a new OU. Use ``--Name`` to name it and ``--Path`` with a distinguished name or GUID to specify a target location.

## Get-ADUser

Will list the properties of a user with a ``--Name`` specified.

## Get-ADOrganizeationalUnit


Will list the properties of a OU with a ``--Name`` specified.