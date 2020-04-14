## Table of Content

- [Generate license](#generate-license)
- [Activate license](#activate-license)
- [Inactivate license](#inactivate-license)

## Generate license

**Sample request**

```
POST /admin/generate HTTP/1.1
Host: localhost:4242
Authorization: admin123
```

**Sample response**

```
{
    "id": "5e6ec9ce571983fd0e468213",
    "license": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.bnVsbA.BF4LHTey6WwVbYuKSP_kyfeB2-PZPEJYHmkdp_R92y4"
}
```

## Activate license

**Sample request**

```
PUT /admin/{id}/activate HTTP/1.1
Host: localhost:4242
Authorization: admin123
```

**Sample response**

```
{
    "message": "Activated"
}
```

## Inactivate license

**Sample request**

```
PUT /admin/{id}/inactivate HTTP/1.1
Host: localhost:4242
Authorization: admin123
```

**Sample response**

```
{
    "message": "Inactivated"
}
```