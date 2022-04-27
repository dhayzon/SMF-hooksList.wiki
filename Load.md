```php

call_integration_hook('integrate__average',array($modSettings['_average']));
											
call_integration_hook('integrate_pre_');
													
if(count($integration_ids=call_integration_hook('integrate_verify_user'))>0)
													
call_integration_hook('integrate_force_tfasetup',array(&$force_tfasetup));
											
call_integration_hook('integrate_verify_tfa',array($id_member,$user_settings));
											
call_integration_hook('integrate_user_info');
													
call_integration_hook('integrate__min_user_settings_columns',array(&$columns_to_));
													
call_integration_hook('integrate__min_user_settings',array(&$user_info_min));
													
call_integration_hook('integrate__board',array(&$custom_column_selects,&$custom_column_parameters));
												
call_integration_hook('integrate_board_info',array(&$board_info,$row));
											
call_integration_hook('integrate__member_data',array(&$select_columns,&$select_tables,&$set));
													
call_integration_hook('integrate_member_context',array(&$memberContext[$user],$user,$display_custom_fields));
													
call_integration_hook('integrate_pre__theme',array(&$id_theme));
													
call_integration_hook('integrate_simple_actions',array(&$simpleActions,&$simpleAreas,&$simpleSubActions,&$extraParams,&$xmlActions));
													
call_integration_hook('integrate__theme');
													
call_integration_hook('pre_cache_quick_get',array(&$key,&$file,&$function,&$params,&$level));
												
call_integration_hook('post_cache_quick_get',array(&$cache_block));
											 
call_integration_hook('cache_put_data',array(&$key,&$value,&$ttl));
												
														
call_integration_hook('cache_get_data',array(&$key,&$ttl,&$value));
												
call_integration_hook('integrate_clean_cache');
													
call_integration_hook('integrate_set_avatar_data',array(&$image,&$data));
```