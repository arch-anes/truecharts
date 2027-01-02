---
title: How-To
---

This is a quick how-to or setup guide to use Authentik and setup a simple Proxy Provider with `traefik` using the Embedded Outpost to use as a Traefik `forwardauth`. <br>
This guide is created with Authentik `2025.2.1`.

## Prerequisites

This guide assumes you're using Traefik as your Reverse Proxy / Ingress provider. Please ensure that you can access your domain properly with Ingress before attempting any further steps.

## Authentik Chart Setup

:::note

The `Authentik` chart has many options, which may enhance or break your chart depending on your setup and are beyond the scope of this guide.

:::

### Chart Values

All of the defaults are fine to start off, only the `.Values` you need to set are password and the ingress settings.

:::note

Note that the `*.domain.com` host config is only needed if you want to use `Forward auth (single application)` in `Authentik`.

:::

```yaml
// .Values
ingress:
  main:
    enabled: true
    hosts:
      - host: auth.domain.com
      - host: "*.domain.com"
        paths:
          - path: /outpost.goauthentik.io
            pathType: Prefix
    integrations:
      traefik:
        enabled: true
      certManager:
        enabled: true
        certificateIssuer: domain-0-le-prod

authentik:
  credentials:
    email: info@domain.com
    password: secretpassword
```

## Authentik GUI Setup

:::note

During testing it is adviced to use Incognito browser windows.

:::

- Browse to `https://auth.domain.com`

Default username is `akadmin` and password is whatever you entered in the chart .Values.

- Once logged in enter the Admin Interface

![Applications-Screen](./img/Applications-Screen.png)

### Create an User

- Create an user or more

![New-User-1](./img/New-User-1.png)
![New-User-2](./img/New-User-2.png)

- Set the users password

![New-User-3](./img/New-User-3.png)

### Create Application based upon subdomain-level access control `Forward auth (single application)`

If you want to use subdomain-level access control, you have to make per subdomain a Provider and an Application.
The example uses `https://sonarr.domain.com/`, make sure your app is reachable and uses a valid certificate beforehand.

1. First step is to create an Application for use with `authentik`.

![Create-Application](./img/Create-Application.png)

2. Specific the `Name` and `Slug` and press `Next`.

![New-Application-1](./img/New-Application-1.png)

3. Choose a Provider `Proxy Provider` and press `Next`.

![New-Application-2](./img/New-Application-2.png)

4.
- Configure Proxy Provider by select `Forward auth (single application)` and fill your `External host`.
- Select the preffered `Authorization flow`
- When you scroll down you can enable `Send HTTP-Basic Authentication` under `Authentication settings` and complete the correct keys for your service here. Don't use a `basicAuth` middleware in the apps' ingress settings. Only use this if your app has build in basic auth support. More information upstream [here](https://docs.goauthentik.io/docs/add-secure-apps/providers/proxy/header_authentication). In this how_to we don't use this.
- press `Next`

![New-Application-2](./img/New-Application-3.png)

5. Choose `Bind existing policy/group/user` to assign an user(s), which are allowed to access. If you assign nothing all users are allowed to access. Press Save Binding

![New-Application-4](./img/New-Application-4.png)

6. Review the Application and submit.

![New-Application-5](./img/New-Application-5.png)


### Create Application based upon domain access control `Forward auth (domain level)`

:::note

This is not further tested during creation of this HOW-TO, feel free to complete.

:::

- If you want no controll per sub domain. You can choose at step 4 above `Forward auth (domain level)`.
- Once there you enter the `main ingress` URL you use to access `authentik` and the `cookie domain` as the main domain you use.
- Call it for example as Application name `All` and as provider name `Provider Domain`.

![New-Application-Domain](./img/New-Application-Domain.png)

### Review Provider

If everything was done properly above, you should have the Provider you created assigned to your Application

![Providers](./img/Providers.png)

### Set Embedded Outpost

- Go to `Outposts` and check directly the healthcheck.

![Outposts](./img/Outposts.png)

- Next step is simply attaching your `application` with the `authentik Embedded Outpost` that has been created automatically. Click the `Edit` button under Actions

![Update-Outposts](./img/Update-Outpost.png)

## Traefik ForwardAuth Setup

The chart can create the Traefik `forwardAuth` middleware for the embedded outpost. Enable it in the `authentik` values:

```yaml
ingressMiddlewares:
  traefik:
    forward-auth:
      enabled: true
```

The address is built from the release, for example `http://authentik-http.authentik.svc.cluster.local:10230/outpost.goauthentik.io/auth/traefik`. The middleware is named `<fullname>-forward-auth`, which is `authentik-forward-auth` for a release named `authentik`.

It passes these headers to the app by default: `X-authentik-username`, `X-authentik-groups`, `X-authentik-entitlements`, `X-authentik-email`, `X-authentik-name` and `X-authentik-uid`. To change them, set `ingressMiddlewares.traefik.forward-auth.data.authResponseHeaders`. The other headers are listed in the [upstream documentation](https://docs.goauthentik.io/docs/add-secure-apps/providers/proxy/server_traefik).

## Add Traefik forwardAuth to Charts

Add the middleware to the ingress of each chart. It lives in the `authentik` namespace, so set `namespace` and `expandObjectName: false`:

```yaml
ingress:
  main:
    enabled: true
    integrations:
      traefik:
        enabled: true
        middlewares:
          - name: authentik-forward-auth
            namespace: authentik
            expandObjectName: false
```

:::note

An `Ingress`, as in the example above, can use a middleware from another namespace by default. Only Traefik `IngressRoute` resources need `providers.kubernetesCRD.allowCrossNamespace` for this.

:::

## Verification it works

- Simply visit any `URL` that you have `Traefik` + the `forwardAuth` middleware enabled

![Verify](./img/Verify.png)

- Login and voila!

![Verify2](./img/Verify-2.png)

## Support

- You can also reach us using [Discord](https://discord.gg/tVsPTHWTtr) for real-time feedback and support
- If you found a bug in our chart, open a Github [issue](https://github.com/truecharts/apps/issues/new/choose) but generally it's advised to contact us on Discord first in most cases.

---

All Rights Reserved - The TrueCharts Project
