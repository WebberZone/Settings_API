---
slug: command-palette
title: "Command palette"
sections: [03-wzsa-extending]
tags: [admin, command-palette, developer, settings-api]
status: publish
order: 6
---

[kbtoc]

Copy `class-command-palette.php`, `class-dialog.php`, and `js/command-palette{.min}.js`, `js/dialog{.min}.js`, and `css/dialog{.min}.css` into the plugin’s admin directory. Change the PHP namespaces and keep the JavaScript and CSS identical across consumers. The integration runs on WordPress 6.9+ where Core enqueues its admin palette. Network admin requires `allow_network` and capabilities appropriate to the network scope.

## Navigation

Declare each shortcut explicitly. Search Core’s palette and compare destinations before adding one. Reuse a banner URL when it points to the intended destination.

```php
new Command_Palette(
    array(
        'prefix'        => 'wzio',
        'product_label' => __( 'Image Optimizer', 'webberzone-image-optimizer' ),
        'commands'      => array(
            array(
                'slug'     => 'delivery-settings',
                'label'    => __( 'Delivery settings', 'webberzone-image-optimizer' ),
                'keywords' => array( 'wzio', 'webp', 'avif' ),
                'url'      => admin_url( 'upload.php?page=wzio-settings#delivery' ),
            ),
        ),
    )
);
```

Use the full product name without “WebberZone” in `product_label` and put abbreviations in `keywords`. The registrar builds IDs as `webberzone/{prefix}/{slug}`. Navigation accepts absolute HTTP(S) URLs and optionally `open_in_new_tab`. The default capability is `manage_options`. Override it with the destination’s capability at registrar or command level.

## AJAX actions

Set `type` to `action` and provide `ajax_action`, `nonce_action`, `nonce_field`, `confirm_message`, `success_message`, and `error_message`. Translate these messages in the consuming plugin. Add `confirm_title`, `confirm_label`, and `cancel_label` to localise the dialog title and both actions; set `destructive` for an operation with lasting consequences. The shared dialog uses native `<dialog>` modal behavior, starts focus on Cancel, supports Escape and keyboard focus cycling, and restores focus to the palette trigger. Cancellation sends no request. The client blocks concurrent requests for the same command and announces the result. Keep destructive and batch operations on their dedicated admin screens.

The same dialog helper handles submit buttons marked with `data-wz-confirm` in Settings API forms. Provide `data-wz-confirm-title`, `data-wz-confirm-label`, and `data-wz-cancel-label` with translated text. Confirmation resumes submission with `requestSubmit()` so browser validation and the submit button value are retained. Use it for actions that need explicit confirmation, including settings resets; use WordPress notices or status messages for ordinary success and error feedback. Do not replace `window.confirm` globally.

When integrating the Settings API, copy `class-dialog.php` and its three assets into the plugin’s `includes/admin/` paths. Keep the shared assets identical across plugins and load them through `Dialog::enqueue_assets()`. The dialog feature-detects `<dialog>` and falls back to the browser prompt only when modal dialog support is unavailable.

## Extensions and asset compatibility

Use `{$prefix}_command_palette_commands` to add or remove raw definitions before validation. Add premium commands through that filter from `includes/pro/`; both editions use the same registrar.

Compatible copies use one script handle and append their own inline registration. When making a breaking change to the client payload, increment the compatibility number in both the WordPress handle and JavaScript registrar name. Regenerate the minified script whenever the source changes.
