# Formats

Every format, its slot, the size it is asked for, and which rules it adds. Full fields are in formats.json; the finished prompt for each is in prompts/.

| format | slot_size | api_size | composition | overrides | presets | qa |
|---|---|---|---|---|---|---|
| photo_ad | 672x336 | 1664x832 | centre |  | regular, real_life_mocks | yes |
| mobile_poster | 470x705 | 976x1456 | full_height |  | regular, real_life_mocks | yes |
| medium_rectangle | 512x432 | 1296x1088 | centre |  | regular | yes |
| real_time_rectangle | 512x432 | 1296x1088 | as_source | R8 | regular | yes |
| banner_01 | 609x95 | 2064x688 | band | R10 | regular, real_life_mocks | yes |
| banner_02 | 480x132 | 2064x688 | band |  | regular, real_life_mocks | yes |
| banner_extra_long | 885x95 | 2064x688 | band | R10 | real_life_mocks | yes |
| skin | 1500x947 | 1488x944 | edges | R12 | regular, real_life_mocks, nfl | yes |
| preroll | 1048x607 | 1552x896 | centre | R11 | regular, real_life_mocks | yes |
| poster_long | 486x1000 | 832x1696 | centre |  | real_life_mocks | yes |
| matching_pairs_cover | 1080x1920 | 896x1584 | one_subject | R9 | regular | yes |
| matching_pairs_back | 1024x1024 | 1184x1184 | one_subject | R9 | regular | yes |
| quiz_cover | 1080x1920 | 896x1584 | scene | R18 | by name only | yes |
| social_story | 1080x1920 | 896x1584 | native_story | R13 | social | yes |
| social_reel | 1080x1920 | 896x1584 | native_reel | R13 | social | yes |
| social_image | 1080x1350 | 1056x1328 | native | R13 | social | yes |
| social_carousel | 1080x1350 | 1056x1328 | one_subject | R13 | social | yes |
| mobile_poster_prism_02 | 470x705 | 976x1456 | poster_design | R13 R14 | prism | yes |
| mobile_poster_prism_03 | 470x705 | 976x1456 | poster_design | R13 R14 | prism | yes |
| mobile_poster_prism_04 | 470x705 | 976x1456 | poster_design | R13 R14 | prism | yes |
| game | 1254x1254 | 1184x1184 | fixed_scene | R17 | nfl | no (template) |
| jersey | 1535x1025 | 1440x960 | jersey_swap | R20 | by name only | no (template) |
| wwc_scene_01 | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_02 | 1671x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_03 | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_04 | 1671x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_05 | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_06 | 1670x941 | 1584x896 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_07 | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_08 | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_09 | 1448x1086 | 1360x1024 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_scene_10 | 1024x765 | 1376x1024 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_hoc_sunset | 1672x941 | 1568x880 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_story_01 | 853x1844 | 800x1744 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_story_02 | 941x1672 | 896x1584 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_story_03 | 941x1671 | 896x1584 | fixed_scene | R24 | wwc27 | no (template) |
| wwc_jersey | 1080x1456 | 1024x1376 | jersey_swap | R20 | by name only | no (template) |
| nfl_photo_ad | 672x336 | 1664x832 | centre | R16 | nfl | yes |
| nfl_banner_02 | 480x132 | 2064x688 | band | R16 | nfl | yes |
| nfl_preroll | 1048x607 | 1552x896 | centre | R11 R16 | nfl | yes |
| nfl_poster_long | 486x1000 | 832x1696 | centre | R16 | nfl | yes |
| nfl_banner_extra_long | 885x95 | 2064x688 | band | R10 R16 | nfl | yes |
| photo_ad_live_push | 672x336 | 1664x832 | centre | R21 | by name only | yes |
| medium_rectangle_raffle | 512x432 | 1296x1088 | centre | R22 | wwc27 | yes |
| social_giveaway | 1080x1350 | 1056x1328 | centre | R12 R23 | wwc27 | yes |
| social_home_of_creators | 1080x1350 | 1056x1328 | centre | R12 R26 | wwc27 | yes |
| preroll_home_of_creators | 1048x607 | 1552x896 | centre | R12 R26 | wwc27 | yes |
