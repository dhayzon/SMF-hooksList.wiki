
 ```php
call_integration_hook('integrate_manage_bans', array(&$subActions));

all_integration_hook('integrate_ban_edit_list', array(&$listOptions));

all_integration_hook('integrate_ban_edit_new', array());

call_integration_hook('integrate_ban_list', array(&$ban_items));

call_integration_hook('integrate_load_addtional_ip_ban', array(&$search_list));

call_integration_hook('integrate_edit_bans', array(&$ban_info, empty($_REQUEST['bg'])));

call_integration_hook('integrate_edit_bans_post', array());

call_integration_hook('integrate_save_triggers', array(&$ban_triggers, &$ban_group));

call_integration_hook('integrate_remove_triggers', array(&$items_ids, $group_id));
```
