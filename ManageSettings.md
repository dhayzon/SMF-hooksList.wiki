
```php
call_integration_hook('integrate_modify_features', array(&$subActions));

call_integration_hook('integrate_modify_modifications', array(&$subActions));

call_integration_hook('integrate_modify_basic_settings', array(&$config_vars));

call_integration_hook('integrate_save_basic_settings');

call_integration_hook('integrate_modify_bbc_settings', array(&$config_vars));

call_integration_hook('integrate_save_bbc_settings', array($bbcTags));

call_integration_hook('integrate_layout_settings', array(&$config_vars));

call_integration_hook('integrate_save_layout_settings');

call_integration_hook('integrate_likes_settings', array(&$config_vars));

call_integration_hook('integrate_save_likes_settings');

call_integration_hook('integrate_mentions_settings', array(&$config_vars));

call_integration_hook('integrate_save_mentions_settings');

call_integration_hook('integrate_warning_settings', array(&$config_vars));

call_integration_hook('integrate_save_warning_settings', array(&$save_vars));

call_integration_hook('integrate_spam_settings', array(&$config_vars));

call_integration_hook('integrate_save_spam_settings', array(&$save_vars));

call_integration_hook('integrate_signature_settings', array(&$config_vars));

call_integration_hook('integrate_apply_signature_settings', array(&$sig, $sig_limits, $disabledTags));

call_integration_hook('integrate_save_signature_settings', array(&$sig_limits, &$bbcTags));

call_integration_hook('integrate_prune_settings', array(&$config_vars, &$prune_toggle, false));

call_integration_hook('integrate_prune_settings', array(&$savevar, &$prune_toggle, true));

call_integration_hook('integrate_general_mod_settings', array(&$config_vars));

call_integration_hook('integrate_save_general_mod_settings', array(&$save_vars));
```
