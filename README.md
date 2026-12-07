# Firebase SDK bundle

A Symfony bundle for the [Firebase Admin PHP SDK](https://github.com/beste/firebase-php).

[![Current version](https://img.shields.io/packagist/v/kreait/firebase-bundle.svg?logo=composer)](https://packagist.org/packages/kreait/firebase-bundle)
[![Monthly Downloads](https://img.shields.io/packagist/dm/kreait/firebase-bundle.svg)](https://packagist.org/packages/kreait/firebase-bundle/stats)
[![Total Downloads](https://img.shields.io/packagist/dt/kreait/firebase-bundle.svg)](https://packagist.org/packages/kreait/firebase-bundle/stats)
[![Tests](https://github.com/beste/firebase-bundle/actions/workflows/tests.yml/badge.svg)](https://github.com/beste/firebase-bundle/actions/workflows/tests.yml)
[![Sponsor](https://img.shields.io/static/v1?logo=GitHub&label=Sponsor&message=%E2%9D%A4&color=ff69b4)](https://github.com/sponsors/jeromegamez)

> [!IMPORTANT]
> **Support the project.** The [Firebase Admin PHP SDK](https://github.com/beste/firebase-php) is downloaded 3M+ times a month and powers thousands of applications.
> If it saves you or your team time, consider [sponsoring its development](https://github.com/sponsors/jeromegamez).

> [!NOTE]
> The project moved from the `kreait` to the `beste` GitHub organization in January 2026.
> The namespace remains `Kreait\Firebase\Symfony\Bundle` and the package name remains `kreait/firebase-bundle`.
> Update your remote URL if you forked or cloned the repository.

- [Overview](#overview)
- [Installation](#installation)
- [Configuration](#configuration)
- [Events](#events)
- [Documentation](#documentation)
- [License](#license)

## Overview

This bundle integrates the [Firebase Admin PHP SDK](https://github.com/beste/firebase-php) into Symfony. It registers Firebase services in the container so server-side PHP applications can access [Firebase](https://firebase.google.com/) through dependency injection.

## Installation

Install the bundle with [Composer](https://getcomposer.org):

```bash
composer require kreait/firebase-bundle
```

Register the bundle in `config/bundles.php` if Symfony Flex does not add it:

```php
// config/bundles.php
return [
    // ...
    Kreait\Firebase\Symfony\Bundle\FirebaseBundle::class => ['all' => true],
];
```

## Configuration

### Minimal

```yaml
# config/packages/firebase.yaml
kreait_firebase:
    projects:
        my_project:
            credentials: '%kernel.project_dir%/config/my_project_credentials.json'
        other_project: # optional
            credentials: '%kernel.project_dir%/config/other_project_credentials.json'
```

The bundle registers these services for each project:

* `kreait_firebase.my_project.app_check`
* `kreait_firebase.my_project.auth`
* `kreait_firebase.my_project.database`
* `kreait_firebase.my_project.firestore`
* `kreait_firebase.my_project.messaging`
* `kreait_firebase.my_project.remote_config`
* `kreait_firebase.my_project.storage`
* `kreait_firebase.other_project.*`

When you configure one project, you can inject its contracts by interface:

* `Kreait\Firebase\Contract\AppCheck`
* `Kreait\Firebase\Contract\Auth`
* `Kreait\Firebase\Contract\Database`
* `Kreait\Firebase\Contract\Firestore`
* `Kreait\Firebase\Contract\Messaging`
* `Kreait\Firebase\Contract\RemoteConfig`
* `Kreait\Firebase\Contract\Storage`

When you configure multiple projects, use named constructor arguments to inject a specific project's contract:

* `Kreait\Firebase\Contract\AppCheck $myProjectAppCheck`
* `Kreait\Firebase\Contract\Auth $myProjectAuth`
* `Kreait\Firebase\Contract\Database $myProjectDatabase`
* `Kreait\Firebase\Contract\Firestore $myProjectFirestore`
* `Kreait\Firebase\Contract\Messaging $myProjectMessaging`
* `Kreait\Firebase\Contract\RemoteConfig $myProjectRemoteConfig`
* `Kreait\Firebase\Contract\Storage $myProjectStorage`

### Full

```yaml
# config/packages/firebase.yaml
kreait_firebase:
    projects:
        my_project:
            # Optional. Path to the project's service account credentials file.
            # When omitted, the SDK uses its default credential discovery:
            # https://firebase-php.readthedocs.io/en/stable/setup.html
            credentials: '%kernel.project_dir%/config/my_project_credentials.json'
            # Optional. Override the Firebase project ID.
            # When omitted, the SDK derives it from the credentials.
            project_id: 'project-b'
            # Optional. Use this project when type-hinting SDK contracts such as
            # Kreait\Firebase\Contract\Auth or Kreait\Firebase\Contract\Messaging.
            default: false
            # Optional. When false, the service and its aliases are private and
            # only available through dependency injection.
            public: true
            # Optional. Set this only when the SDK cannot build the Realtime
            # Database URL from the service account project ID.
            database_uri: 'https://my_project.firebaseio.com'
            # Optional. Scope the Authentication client to a Firebase tenant.
            tenant_id: 'tenant-id'
            # Optional. Service ID of a cache for Google's public ID token keys.
            verifier_cache: null # Example: cache.app
            # Optional. Service ID of a cache for Firebase authentication tokens.
            auth_token_cache: null # Example: cache.app
            # Optional. Service ID of a cache for Google's public AppCheck keys.
            key_set_cache: null # Example: cache.app
            # Optional. Service ID of a Kreait\Firebase\Http\HttpClientOptions service.
            http_client_options: null # Example: app.firebase.http_client_options
            # Optional. Service ID of a PSR-14 event dispatcher.
            event_dispatcher: null # Example: event_dispatcher
```

## Events

To receive SDK events through Symfony's event dispatcher, set `event_dispatcher` on a project:

```yaml
# config/packages/firebase.yaml
kreait_firebase:
    projects:
        my_project:
            event_dispatcher: 'event_dispatcher'
```

Register a listener for any of the [SDK's published events](https://firebase-php.readthedocs.io/en/stable/events.html):

```php
<?php

namespace App\EventListener;

use Kreait\Firebase\Messaging\Event\MessagesSent;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener]
final readonly class FirebaseMessagesSentListener
{
    public function __invoke(MessagesSent $event): void
    {
        // $event->report, $event->validateOnly
    }
}
```

## Documentation

Read the [Firebase Admin PHP SDK documentation](https://firebase-php.readthedocs.io/) for usage details on the SDK.

## License

This project is licensed under the [MIT License](LICENSE).

Your use of Firebase is governed by the [Terms of Service for Firebase Services](https://firebase.google.com/terms/).
