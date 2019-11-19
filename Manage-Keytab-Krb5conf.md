This wiki documents how to manage keytab and krb5.conf using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

## Install keytab

Following sample service request will install a keytab on Weave instance if no one with same id already exists.

```html
POST: http://localhost:8080/admin/batch/security/keytab/install
```

BODY

```json
{
  "name": "hadoop.client123",
  "encodedContent": "a2V5dGFiIGNvbnRlbnQ="
}
```
## List installed keytab(s)

Following service request will list all installed keytab(s).

```html
POST: http://localhost:8080/admin/batch/security/keytab/list
```

## Uninstall keytab

Following service request will uninstall specified keytab.

```html
POST: http://localhost:8080/admin/batch/security/keytab/uninstall?name=hadoop.client123
```

## Install krb5.conf

Following sample service request will install a krb5.conf on Weave instance if no one with same id already exists.

```html
POST: http://localhost:8080/admin/batch/security/krb5conf/install
```

BODY

```json
{
  "name": "hadoop.client123",
  "encodedContent": "a2V5dGFiIGNvbnRlbnQ="
}
```
## List installed krb5.conf(s)

Following service request will list all installed krb5.conf(s).

```html
POST: http://localhost:8080/admin/batch/security/krb5conf/list
```

## Uninstall krb5.conf

Following service request will uninstall specified krb5.conf.

```html
POST: http://localhost:8080/admin/batch/security/krb5conf/uninstall?name=hadoop.client123
```
