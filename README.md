Last updated: 2026-12-07

# مكتبة mbake للغة APL

مكتبة mbake للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mbake`.

## التثبيت

```
عمار مكتبة تحميل mbake
```

أو من داخل مشروعك:

```apl
استورد mbake
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mbake`، فلازم تكون متسطبة:

```
pip install mbake
```

## الكلمات اللي بتضيفها

**256 عنصراً عربياً** (الدوال: 216، الثوابت: 40).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مباك_إعداد_إعداد` | `mbake.config.Config` | دالة |
| `مباك_إعداد_إعداد_إلى_قاموس` | `mbake.config.Config.to_dict` | دالة |
| `مباك_إعداد_إعداد_افتراضي_إعداد_مسار` | `mbake.config.Config.default_config_path` | دالة |
| `مباك_إعداد_إعداد_جد_إعداد_مسار` | `mbake.config.Config.find_config_path` | دالة |
| `مباك_إعداد_إعداد_جد_بروجيكت_إعداد_مسار` | `mbake.config.Config.find_project_config_path` | دالة |
| `مباك_إعداد_إعداد_حمّل` | `mbake.config.Config.load` | دالة |
| `مباك_إعداد_إعداد_حمّل_ور_افتراضي` | `mbake.config.Config.load_or_default` | دالة |
| `مباك_إعداد_إعداد_ديتيرمين_إعداد_مسار` | `mbake.config.Config.determine_config_path` | دالة |
| `مباك_إعداد_بروجيكت_إعداد_كانديداتيس` | `mbake.config.project_config_candidates` | دالة |
| `مباك_إعداد_جلب_اكتيف_كوماند_اسم` | `mbake.config.get_active_command_name` | دالة |
| `مباك_إعداد_فورماتير_إعداد` | `mbake.config.FormatterConfig` | دالة |
| `مباك_إعداد_هل_فاليد_سينتاكس_تشيك_مهلة` | `mbake.config.is_valid_syntax_check_timeout` | دالة |
| `مباك_كلي_إعداد` | `mbake.cli.config` | دالة |
| `مباك_كلي_جلب_كوماند_اسم` | `mbake.cli.get_command_name` | دالة |
| `مباك_كلي_جلب_كونسول` | `mbake.cli.get_console` | دالة |
| `مباك_كلي_حدّث` | `mbake.cli.update` | دالة |
| `مباك_كلي_سيتوب_تسجيل` | `mbake.cli.setup_logging` | دالة |
| `مباك_كلي_سيتوب_كوماند` | `mbake.cli.setup_command` | دالة |
| `مباك_كلي_فاليدات` | `mbake.cli.validate` | دالة |
| `مباك_كلي_فورمات` | `mbake.cli.format` | دالة |
| `مباك_كلي_فيرسيون_رد_نداء` | `mbake.cli.version_callback` | دالة |
| `مباك_كلي_كومبليتيونس` | `mbake.cli.completions` | دالة |
| `مباك_كلي_مين` | `mbake.cli.main` | دالة |
| `مباك_كلي_مين_رد_نداء` | `mbake.cli.main_callback` | دالة |
| `مباك_كلي_ينيت` | `mbake.cli.init` | دالة |
| `مباك_كور_روليس_اسيجنمينت_اليجنمينت_اسيجنمينت_اليجنمينت_رول` | `mbake.core.rules.assignment_alignment.AssignmentAlignmentRule` | دالة |
| `مباك_كور_روليس_اسيجنمينت_اليجنمينت_اسيجنمينت_اليجنمينت_رول_فورمات` | `mbake.core.rules.assignment_alignment.AssignmentAlignmentRule.format` | دالة |
| `مباك_كور_روليس_اسيجنمينت_سباسينج_اسيجنمينت_سباسينج_رول` | `mbake.core.rules.assignment_spacing.AssignmentSpacingRule` | دالة |
| `مباك_كور_روليس_اسيجنمينت_سباسينج_اسيجنمينت_سباسينج_رول_فورمات` | `mbake.core.rules.assignment_spacing.AssignmentSpacingRule.format` | دالة |
| `مباك_كور_روليس_باتيرن_سباسينج_باتيرن_سباسينج_رول` | `mbake.core.rules.pattern_spacing.PatternSpacingRule` | دالة |
| `مباك_كور_روليس_باتيرن_سباسينج_باتيرن_سباسينج_رول_فورمات` | `mbake.core.rules.pattern_spacing.PatternSpacingRule.format` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول` | `mbake.core.rules.tabs.TabsRule` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_اقرأ_أسطر` | `mbake.core.rules.tabs.TabsRule.read_lines` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_اقرأ_أسطر_ويثاوت_فوني` | `mbake.core.rules.tabs.TabsRule.read_lines_without_phony` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_ريدس_بريفيكس_اس_ماك` | `mbake.core.rules.tabs.TabsRule.reads_prefix_as_make` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_فورمات` | `mbake.core.rules.tabs.TabsRule.format` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_فوني_أسطر_موف` | `mbake.core.rules.tabs.TabsRule.phony_lines_move` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_كونفيرتس_إلى_ريسيب` | `mbake.core.rules.tabs.TabsRule.converts_to_recipe` | دالة |
| `مباك_كور_روليس_تابس_تابس_رول_ماك_ريدينج` | `mbake.core.rules.tabs.TabsRule.make_reading` | دالة |
| `مباك_كور_روليس_تابس_ماك_ريدينج` | `mbake.core.rules.tabs.MakeReading` | دالة |
| `مباك_كور_روليس_تارجيت_سباسينج_تارجيت_سباسينج_رول` | `mbake.core.rules.target_spacing.TargetSpacingRule` | دالة |
| `مباك_كور_روليس_تارجيت_سباسينج_تارجيت_سباسينج_رول_فورمات` | `mbake.core.rules.target_spacing.TargetSpacingRule.format` | دالة |
| `مباك_كور_روليس_تارجيت_فاليداتيون_تارجيت_فاليداتيون_رول` | `mbake.core.rules.target_validation.TargetValidationRule` | دالة |
| `مباك_كور_روليس_تارجيت_فاليداتيون_تارجيت_فاليداتيون_رول_فورمات` | `mbake.core.rules.target_validation.TargetValidationRule.format` | دالة |
| `مباك_كور_روليس_دوبليكات_تارجيتس_دوبليكات_تارجيت_رول` | `mbake.core.rules.duplicate_targets.DuplicateTargetRule` | دالة |
| `مباك_كور_روليس_دوبليكات_تارجيتس_دوبليكات_تارجيت_رول_فورمات` | `mbake.core.rules.duplicate_targets.DuplicateTargetRule.format` | دالة |
| `مباك_كور_روليس_رول_نوع_ديتيكتيون_رول_نوع` | `mbake.core.rules.rule_type_detection.RuleType` | دالة |
| `مباك_كور_روليس_رول_نوع_ديتيكتيون_رول_نوع_ديتيكتيون_رول` | `mbake.core.rules.rule_type_detection.RuleTypeDetectionRule` | دالة |
| `مباك_كور_روليس_رول_نوع_ديتيكتيون_رول_نوع_ديتيكتيون_رول_فورمات` | `mbake.core.rules.rule_type_detection.RuleTypeDetectionRule.format` | دالة |
| `مباك_كور_روليس_ريسيب_فاليداتيون_ريسيب_فاليداتيون_رول` | `mbake.core.rules.recipe_validation.RecipeValidationRule` | دالة |
| `مباك_كور_روليس_ريسيب_فاليداتيون_ريسيب_فاليداتيون_رول_أبداً_ادس_تاب` | `mbake.core.rules.recipe_validation.RecipeValidationRule.never_adds_tab` | دالة |
| `مباك_كور_روليس_ريسيب_فاليداتيون_ريسيب_فاليداتيون_رول_سطر_فاكتس` | `mbake.core.rules.recipe_validation.RecipeValidationRule.line_facts` | دالة |
| `مباك_كور_روليس_ريسيب_فاليداتيون_ريسيب_فاليداتيون_رول_فورمات` | `mbake.core.rules.recipe_validation.RecipeValidationRule.format` | دالة |
| `مباك_كور_روليس_ريسيب_فاليداتيون_ريسيب_فاليداتيون_رول_هل_ميسينج_ريسيب_تاب` | `mbake.core.rules.recipe_validation.RecipeValidationRule.is_missing_recipe_tab` | دالة |
| `مباك_كور_روليس_سبيسيال_تارجيت_فاليداتيون_سبيسيال_تارجيت_فاليداتيون_رول` | `mbake.core.rules.special_target_validation.SpecialTargetValidationRule` | دالة |
| `مباك_كور_روليس_سبيسيال_تارجيت_فاليداتيون_سبيسيال_تارجيت_فاليداتيون_رول_فورمات` | `mbake.core.rules.special_target_validation.SpecialTargetValidationRule.format` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_اقرأ_ماكيفيل` | `mbake.core.rules.suffix_validation.read_makefile` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_تشيكيد_كلمات` | `mbake.core.rules.suffix_validation.checked_words` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_رول_سطر` | `mbake.core.rules.suffix_validation.RuleLine` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_سوفيكس_فاليداتيون_رول` | `mbake.core.rules.suffix_validation.SuffixValidationRule` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_سوفيكس_فاليداتيون_رول_فورمات` | `mbake.core.rules.suffix_validation.SuffixValidationRule.format` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_سوفيكس_قائمة` | `mbake.core.rules.suffix_validation.suffix_list` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_ماكيفيل_ريدينج` | `mbake.core.rules.suffix_validation.MakefileReading` | دالة |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_هل_سوفيكس_رول_تارجيت` | `mbake.core.rules.suffix_validation.is_suffix_rule_target` | دالة |
| `مباك_كور_روليس_شيل_شيل_فورماتينج_رول` | `mbake.core.rules.shell.ShellFormattingRule` | دالة |
| `مباك_كور_روليس_شيل_شيل_فورماتينج_رول_فورمات` | `mbake.core.rules.shell.ShellFormattingRule.format` | دالة |
| `مباك_كور_روليس_فوني_فوني_رول` | `mbake.core.rules.phony.PhonyRule` | دالة |
| `مباك_كور_روليس_فوني_فوني_رول_فورمات` | `mbake.core.rules.phony.PhonyRule.format` | دالة |
| `مباك_كور_روليس_فينال_نيولين_فينال_نيولين_رول` | `mbake.core.rules.final_newline.FinalNewlineRule` | دالة |
| `مباك_كور_روليس_فينال_نيولين_فينال_نيولين_رول_فورمات` | `mbake.core.rules.final_newline.FinalNewlineRule.format` | دالة |
| `مباك_كور_روليس_كونتينواتيون_كونتينواتيون_رول` | `mbake.core.rules.continuation.ContinuationRule` | دالة |
| `مباك_كور_روليس_كونتينواتيون_كونتينواتيون_رول_فورمات` | `mbake.core.rules.continuation.ContinuationRule.format` | دالة |
| `مباك_كور_روليس_كونديتيونالس_كونديتيونال_رول` | `mbake.core.rules.conditionals.ConditionalRule` | دالة |
| `مباك_كور_روليس_كونديتيونالس_كونديتيونال_رول_فورمات` | `mbake.core.rules.conditionals.ConditionalRule.format` | دالة |
| `مباك_كور_روليس_وهيتيسباك_وهيتيسباك_رول` | `mbake.core.rules.whitespace.WhitespaceRule` | دالة |
| `مباك_كور_روليس_وهيتيسباك_وهيتيسباك_رول_فورمات` | `mbake.core.rules.whitespace.WhitespaceRule.format` | دالة |
| `مباك_كور_فورماتير_فورماتير_نتيجة` | `mbake.core.formatter.FormatterResult` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير` | `mbake.core.formatter.MakefileFormatter` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_ريجيستير_رول` | `mbake.core.formatter.MakefileFormatter.register_rule` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_فاليدات_أسطر` | `mbake.core.formatter.MakefileFormatter.validate_lines` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_فاليدات_ملف` | `mbake.core.formatter.MakefileFormatter.validate_file` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_فورمات` | `mbake.core.formatter.MakefileFormatter.format` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_فورمات_أسطر` | `mbake.core.formatter.MakefileFormatter.format_lines` | دالة |
| `مباك_كور_فورماتير_ماكيفيل_فورماتير_فورمات_ملف` | `mbake.core.formatter.MakefileFormatter.format_file` | دالة |
| `مباك_كومبليتيونس_اكتب_كومبليتيون_سكريبت` | `mbake.completions.write_completion_script` | دالة |
| `مباك_كومبليتيونس_جلب_باش_كومبليتيون` | `mbake.completions.get_bash_completion` | دالة |
| `مباك_كومبليتيونس_جلب_زش_كومبليتيون` | `mbake.completions.get_zsh_completion` | دالة |
| `مباك_كومبليتيونس_جلب_فيش_كومبليتيون` | `mbake.completions.get_fish_completion` | دالة |
| `مباك_كومبليتيونس_جلب_كوماند_اسم` | `mbake.completions.get_command_name` | دالة |
| `مباك_كومبليتيونس_جلب_كومبليتيون_سكريبت` | `mbake.completions.get_completion_script` | دالة |
| `مباك_كومبليتيونس_شيل_نوع` | `mbake.completions.ShellType` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس` | `mbake.utils.pattern_utils.PatternUtils` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_ابلي_اسيجنمينت_سباسينج` | `mbake.utils.pattern_utils.PatternUtils.apply_assignment_spacing` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_جلب_كونديتيونال_يندينت_ليفيل` | `mbake.utils.pattern_utils.PatternUtils.get_conditional_indent_level` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_فورمات_باتيرن_رول` | `mbake.utils.pattern_utils.PatternUtils.format_pattern_rule` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_فورمات_تارجيت_كولون` | `mbake.utils.pattern_utils.PatternUtils.format_target_colon` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_قيمة_هل_كولون_ساف` | `mbake.utils.pattern_utils.PatternUtils.value_is_colon_safe` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_هل_دريف_مسار` | `mbake.utils.pattern_utils.PatternUtils.is_drive_path` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_هل_كونديتيونال_ديريكتيف` | `mbake.utils.pattern_utils.PatternUtils.is_conditional_directive` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_هل_ورل_ليك` | `mbake.utils.pattern_utils.PatternUtils.is_url_like` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_هل_يسو_تاريخ_ووقت_ليك` | `mbake.utils.pattern_utils.PatternUtils.is_iso_datetime_like` | دالة |
| `مباك_وتيلس_باتيرن_وتيلس_باتيرن_وتيلس_يحتوي_اسيجنمينت` | `mbake.utils.pattern_utils.PatternUtils.contains_assignment` | دالة |
| `مباك_وتيلس_رول_كونتيكست_اكسيبتيد_ديفينيتيون` | `mbake.utils.rule_context.accepted_definition` | دالة |
| `مباك_وتيلس_رول_كونتيكست_تارجيت_فاريابل_اسيجنمينت` | `mbake.utils.rule_context.target_variable_assignment` | دالة |
| `مباك_وتيلس_رول_كونتيكست_تارجيتليس_رول_سطر` | `mbake.utils.rule_context.targetless_rule_line` | دالة |
| `مباك_وتيلس_رول_كونتيكست_تضمين_وهيتيسباك_أسطر` | `mbake.utils.rule_context.include_whitespace_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_دانجلينج_باكسلاش_ريبيرس` | `mbake.utils.rule_context.dangling_backslash_repairs` | دالة |
| `مباك_وتيلس_رول_كونتيكست_دانجلينج_ريبيرس` | `mbake.utils.rule_context.DanglingRepairs` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ديفين_بودي_أسطر` | `mbake.utils.rule_context.define_body_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريبير_دانجلينج_باكسلاشيس` | `mbake.utils.rule_context.repair_dangling_backslashes` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريبيريد_ريدينجس` | `mbake.utils.rule_context.repaired_readings` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريسيب_بريفيكسيس` | `mbake.utils.rule_context.recipe_prefixes` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريسيب_سطر_فولوس` | `mbake.utils.rule_context.recipe_line_follows` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريسيب_من_فوني_فقط` | `mbake.utils.rule_context.recipe_of_phony_only` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريسيب_نص_أسطر` | `mbake.utils.rule_context.RecipeTextLines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ريسيب_نص_أسطر_2` | `mbake.utils.rule_context.recipe_text_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ستاندس_الون_اس_سينتاكس` | `mbake.utils.rule_context.stands_alone_as_syntax` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ستاندس_الون_ويثاوت_تارجيتس` | `mbake.utils.rule_context.stands_alone_without_targets` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ستريب_دانجلينج_باكسلاشيس` | `mbake.utils.rule_context.strip_dangling_backslashes` | دالة |
| `مباك_وتيلس_رول_كونتيكست_سطر_حالة` | `mbake.utils.rule_context.LineState` | دالة |
| `مباك_وتيلس_رول_كونتيكست_سطر_حسب_سطر_بريفيكسيس` | `mbake.utils.rule_context.line_by_line_prefixes` | دالة |
| `مباك_وتيلس_رول_كونتيكست_سكان_ماكيفيل` | `mbake.utils.rule_context.scan_makefile` | دالة |
| `مباك_وتيلس_رول_كونتيكست_سيجنيفيكانت_وهيتيسباك_أسطر` | `mbake.utils.rule_context.significant_whitespace_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_قيمة_وهيتيسباك_أسطر` | `mbake.utils.rule_context.value_whitespace_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_كلينوب_ريدينجس` | `mbake.utils.rule_context.cleanup_readings` | دالة |
| `مباك_وتيلس_رول_كونتيكست_لوجيكال_أسطر_اقرأ` | `mbake.utils.rule_context.logical_lines_read` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ماك_كيندس` | `mbake.utils.rule_context.make_kinds` | دالة |
| `مباك_وتيلس_رول_كونتيكست_نهاية_رول_كونتيكست` | `mbake.utils.rule_context.ends_rule_context` | دالة |
| `مباك_وتيلس_رول_كونتيكست_نون_رول_كونتينواتيون_أسطر` | `mbake.utils.rule_context.NonRuleContinuationLines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_هل_اوتوماك_كونديتيونال` | `mbake.utils.rule_context.is_automake_conditional` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ورفانيد_ريسيب_أسطر` | `mbake.utils.rule_context.orphaned_recipe_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_وهيتيسباك_ريسيب_أسطر` | `mbake.utils.rule_context.whitespace_recipe_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_يمبتي_ريسيب_أسطر` | `mbake.utils.rule_context.empty_recipe_lines` | دالة |
| `مباك_وتيلس_رول_كونتيكست_يمبتي_ريسيبيس_إلى_كيب` | `mbake.utils.rule_context.empty_recipes_to_keep` | دالة |
| `مباك_وتيلس_رول_كونتيكست_ينلين_ريسيب_بدء` | `mbake.utils.rule_context.inline_recipe_start` | دالة |
| `مباك_وتيلس_سطر_وتيلس_بروتيكت_سطر_بريكس` | `mbake.utils.line_utils.protect_line_breaks` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ريستور_سطر_بريكس` | `mbake.utils.line_utils.restore_line_breaks` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس` | `mbake.utils.line_utils.LineUtils` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_أول_تارجيت_سطر` | `mbake.utils.line_utils.LineUtils.first_target_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_إنشاء_ديفين_بلوك_بروسيسور` | `mbake.utils.line_utils.LineUtils.create_define_block_processor` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_اربط_لوجيكال_سطر` | `mbake.utils.line_utils.LineUtils.join_logical_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_بارس_فاريابل_اسيجنمينت` | `mbake.utils.line_utils.LineUtils.parse_variable_assignment` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_بروسيس_أسطر_ويث_ستاندارد_سكيبينج` | `mbake.utils.line_utils.LineUtils.process_lines_with_standard_skipping` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_جد_كومينت_بدء` | `mbake.utils.line_utils.LineUtils.find_comment_start` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_جد_ونكوتيد_حرف` | `mbake.utils.line_utils.LineUtils.find_unquoted_char` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_جلب_اكتيف_ريسيب_بريفيكس` | `mbake.utils.line_utils.LineUtils.get_active_recipe_prefix` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_جلب_ديفين_بلوك_كونتيكست` | `mbake.utils.line_utils.LineUtils.get_define_block_context` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_جلب_كونديتيونال_ديبث` | `mbake.utils.line_utils.LineUtils.get_conditional_depth` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_ديتيكت_ديفين_بلوك_يندينتاتيون` | `mbake.utils.line_utils.LineUtils.detect_define_block_indentation` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_ديريكتيف_كلمة` | `mbake.utils.line_utils.LineUtils.directive_word` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_ديفين_بودي_ديريكتيف` | `mbake.utils.line_utils.LineUtils.define_body_directive` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_شاولد_سكيب_سطر` | `mbake.utils.line_utils.LineUtils.should_skip_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_شاولد_سكيب_ماكيفيل_سطر` | `mbake.utils.line_utils.LineUtils.should_skip_makefile_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_عدد_تريلينج_باكسلاشيس` | `mbake.utils.line_utils.LineUtils.count_trailing_backslashes` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_فورمات_خطأ_ميساج` | `mbake.utils.line_utils.LineUtils.format_error_message` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_كولون_هل_تارجيت_سيباراتور` | `mbake.utils.line_utils.LineUtils.colon_is_target_separator` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_ناميس_تارجيت` | `mbake.utils.line_utils.LineUtils.names_target` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_نهاية_ويث_كونتينواتيون` | `mbake.utils.line_utils.LineUtils.ends_with_continuation` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_نورماليز_ديفين_بلوك_يندينتاتيون` | `mbake.utils.line_utils.LineUtils.normalize_define_block_indentation` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_نورماليز_وهيتيسباك` | `mbake.utils.line_utils.LineUtils.normalize_whitespace` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_تارجيت_سبيسيفيك_فاريابل` | `mbake.utils.line_utils.LineUtils.is_target_specific_variable` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_تارجيت_سطر` | `mbake.utils.line_utils.LineUtils.is_target_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_تيمبلات_بلاسيهولدير_تارجيت` | `mbake.utils.line_utils.LineUtils.is_template_placeholder_target` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ريسيب_سطر` | `mbake.utils.line_utils.LineUtils.is_recipe_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ريسيب_سطر_ويث_بريفيكس` | `mbake.utils.line_utils.LineUtils.is_recipe_line_with_prefix` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ريسيب_سطر_ين_ديفين_تيمبلات` | `mbake.utils.line_utils.LineUtils.is_recipe_line_in_define_template` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ريفيرينك_فقط` | `mbake.utils.line_utils.LineUtils.is_reference_only` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_فاريابل_اسيجنمينت` | `mbake.utils.line_utils.LineUtils.is_variable_assignment` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_فاريابل_اسيجنمينت_ويث_كولون` | `mbake.utils.line_utils.LineUtils.is_variable_assignment_with_colon` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_فونكتيون_استدعاء_فقط` | `mbake.utils.line_utils.LineUtils.is_function_call_only` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_كونتينواتيون_سطر` | `mbake.utils.line_utils.LineUtils.is_continuation_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_كونديتيونال_بدء` | `mbake.utils.line_utils.LineUtils.is_conditional_start` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_كونديتيونال_ميدل` | `mbake.utils.line_utils.LineUtils.is_conditional_middle` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_كونديتيونال_نهاية` | `mbake.utils.line_utils.LineUtils.is_conditional_end` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ماكيفيل_كونستروكت` | `mbake.utils.line_utils.LineUtils.is_makefile_construct` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_هل_ينسيد_ديفين_بلوك` | `mbake.utils.line_utils.LineUtils.is_inside_define_block` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_يكسباندس_إلى_بلانكس` | `mbake.utils.line_utils.LineUtils.expands_to_blanks` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_يملك_دانجلينج_باكسلاش` | `mbake.utils.line_utils.LineUtils.has_dangling_backslash` | دالة |
| `مباك_وتيلس_سطر_وتيلس_سطر_وتيلس_يملك_سيميكولون_عند_ثانية_سكان` | `mbake.utils.line_utils.LineUtils.has_semicolon_on_second_scan` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس` | `mbake.utils.line_utils.ShellUtils` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_آخر_سطر_ستارتس_ين_كوتيس` | `mbake.utils.line_utils.ShellUtils.last_line_starts_in_quotes` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_ريسيب_بلوك_هل_وهيتيسباك_سينسيتيف` | `mbake.utils.line_utils.ShellUtils.recipe_block_is_whitespace_sensitive` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_ريسيب_ريوريت_بريسيرفيس_شيل_نص` | `mbake.utils.line_utils.ShellUtils.recipe_rewrite_preserves_shell_text` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_ريسيبيس_ار_شيل_وباكوي` | `mbake.utils.line_utils.ShellUtils.recipes_are_shell_opaque` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_كيب_شيل_نص` | `mbake.utils.line_utils.ShellUtils.keep_shell_text` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_هل_شيل_كونترول_بدء` | `mbake.utils.line_utils.ShellUtils.is_shell_control_start` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_هل_شيل_كونترول_نهاية` | `mbake.utils.line_utils.ShellUtils.is_shell_control_end` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_وسيس_ونيشيل` | `mbake.utils.line_utils.ShellUtils.uses_oneshell` | دالة |
| `مباك_وتيلس_سطر_وتيلس_شيل_وتيلس_يحتوي_شيل_وبيراتورس` | `mbake.utils.line_utils.ShellUtils.contains_shell_operators` | دالة |
| `مباك_وتيلس_سطر_وتيلس_فاريابل_اسيجنمينت` | `mbake.utils.line_utils.VariableAssignment` | دالة |
| `مباك_وتيلس_سطر_وتيلس_فوني_اناليزير` | `mbake.utils.line_utils.PhonyAnalyzer` | دالة |
| `مباك_وتيلس_سطر_وتيلس_فوني_اناليزير_ديتيكت_فوني_تارجيتس_يكسكلودينج_كونديتيونالس` | `mbake.utils.line_utils.PhonyAnalyzer.detect_phony_targets_excluding_conditionals` | دالة |
| `مباك_وتيلس_سطر_وتيلس_فوني_اناليزير_هل_تارجيت_فوني` | `mbake.utils.line_utils.PhonyAnalyzer.is_target_phony` | دالة |
| `مباك_وتيلس_سطر_وتيلس_قسّم_ماكيفيل_أسطر` | `mbake.utils.line_utils.split_makefile_lines` | دالة |
| `مباك_وتيلس_سطر_وتيلس_كونديتيونال_تراكير` | `mbake.utils.line_utils.ConditionalTracker` | دالة |
| `مباك_وتيلس_سطر_وتيلس_كونديتيونال_تراكير_ار_موتوالي_يكسكلوسيف` | `mbake.utils.line_utils.ConditionalTracker.are_mutually_exclusive` | دالة |
| `مباك_وتيلس_سطر_وتيلس_كونديتيونال_تراكير_بروسيس_سطر` | `mbake.utils.line_utils.ConditionalTracker.process_line` | دالة |
| `مباك_وتيلس_سطر_وتيلس_كونديتيونال_تراكير_ريسيت` | `mbake.utils.line_utils.ConditionalTracker.reset` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ماكيفيل_بارسير` | `mbake.utils.line_utils.MakefileParser` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ماكيفيل_بارسير_بارس_تارجيتس_اند_ريسيبيس` | `mbake.utils.line_utils.MakefileParser.parse_targets_and_recipes` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ماكيفيل_بارسير_جد_فوني_ينسيرتيون_بوينت` | `mbake.utils.line_utils.MakefileParser.find_phony_insertion_point` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ماكيفيل_بارسير_يكستراكت_فوني_تارجيتس` | `mbake.utils.line_utils.MakefileParser.extract_phony_targets` | دالة |
| `مباك_وتيلس_سطر_وتيلس_ماكيفيل_بارسير_يملك_فوني_ديكلاراتيونس` | `mbake.utils.line_utils.MakefileParser.has_phony_declarations` | دالة |
| `مباك_وتيلس_سطر_وتيلس_نورماليز_نيولينيس` | `mbake.utils.line_utils.normalize_newlines` | دالة |
| `مباك_وتيلس_فورمات_ديسابل_فورمات_ديسابل_هاندلير` | `mbake.utils.format_disable.FormatDisableHandler` | دالة |
| `مباك_وتيلس_فورمات_ديسابل_فورمات_ديسابل_هاندلير_ابلي_ديسابليد_ريجيونس` | `mbake.utils.format_disable.FormatDisableHandler.apply_disabled_regions` | دالة |
| `مباك_وتيلس_فورمات_ديسابل_فورمات_ديسابل_هاندلير_جد_ديسابليد_ريجيونس` | `mbake.utils.format_disable.FormatDisableHandler.find_disabled_regions` | دالة |
| `مباك_وتيلس_فورمات_ديسابل_فورمات_ديسابل_هاندلير_هل_فورمات_ديسابليد_سطر` | `mbake.utils.format_disable.FormatDisableHandler.is_format_disabled_line` | دالة |
| `مباك_وتيلس_فورمات_ديسابل_فورمات_ريجيون` | `mbake.utils.format_disable.FormatRegion` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_بارس_فيرسيون` | `mbake.utils.version_utils.parse_version` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_تشيك_فور_وبداتيس` | `mbake.utils.version_utils.check_for_updates` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_جلب_بيبي_فيرسيون` | `mbake.utils.version_utils.get_pypi_version` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_جلب_ينستاليد_لوكاتيون` | `mbake.utils.version_utils.get_installed_location` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_حدّث_باكاج` | `mbake.utils.version_utils.update_package` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_فيرسيون_خطأ` | `mbake.utils.version_utils.VersionError` | دالة |
| `مباك_وتيلس_فيرسيون_وتيلس_هل_ديفيلوبمينت_ينستال` | `mbake.utils.version_utils.is_development_install` | دالة |
| `مباك_إعداد_MAX_سينتاكس_CHECK_مهلة` | `mbake.config.MAX_SYNTAX_CHECK_TIMEOUT` | ثابت |
| `مباك_إعداد_بروجيكت_إعداد_فيلينام` | `mbake.config.PROJECT_CONFIG_FILENAME` | ثابت |
| `مباك_كلي_MAX_سينتاكس_CHECK_مهلة` | `mbake.cli.MAX_SYNTAX_CHECK_TIMEOUT` | ثابت |
| `مباك_كلي_افتراضي_إعداد` | `mbake.cli.DEFAULT_CONFIG` | ثابت |
| `مباك_كور_روليس_تابس_ENDEF` | `mbake.core.rules.tabs.ENDEF` | ثابت |
| `مباك_كور_روليس_تابس_OTHER` | `mbake.core.rules.tabs.OTHER` | ثابت |
| `مباك_كور_روليس_تابس_RULE` | `mbake.core.rules.tabs.RULE` | ثابت |
| `مباك_كور_روليس_تابس_اسيجنمينت` | `mbake.core.rules.tabs.ASSIGNMENT` | ثابت |
| `مباك_كور_روليس_تابس_تارجيت_فاريابل` | `mbake.core.rules.tabs.TARGET_VARIABLE` | ثابت |
| `مباك_كور_روليس_تابس_ديريكتيف` | `mbake.core.rules.tabs.DIRECTIVE` | ثابت |
| `مباك_كور_روليس_تابس_ديفين` | `mbake.core.rules.tabs.DEFINE` | ثابت |
| `مباك_كور_روليس_تابس_ريسيب` | `mbake.core.rules.tabs.RECIPE` | ثابت |
| `مباك_كور_روليس_تابس_فونكتيون_CALL` | `mbake.core.rules.tabs.FUNCTION_CALL` | ثابت |
| `مباك_كور_روليس_تابس_كونديتيونال` | `mbake.core.rules.tabs.CONDITIONAL` | ثابت |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_OTHER` | `mbake.core.rules.suffix_validation.OTHER` | ثابت |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_RULE` | `mbake.core.rules.suffix_validation.RULE` | ثابت |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_ديريكتيف` | `mbake.core.rules.suffix_validation.DIRECTIVE` | ثابت |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_ريسيب` | `mbake.core.rules.suffix_validation.RECIPE` | ثابت |
| `مباك_كور_روليس_سوفيكس_فاليداتيون_فونكتيون_CALL` | `mbake.core.rules.suffix_validation.FUNCTION_CALL` | ثابت |
| `مباك_كور_روليس_فوني_ENDEF` | `mbake.core.rules.phony.ENDEF` | ثابت |
| `مباك_كور_روليس_فوني_ريسيب` | `mbake.core.rules.phony.RECIPE` | ثابت |
| `مباك_كور_روليس_كونتينواتيون_دانجلينج_باكسلاش_وارنينج` | `mbake.core.rules.continuation.DANGLING_BACKSLASH_WARNING` | ثابت |
| `مباك_كور_روليس_كونتينواتيون_ريسيب` | `mbake.core.rules.continuation.RECIPE` | ثابت |
| `مباك_كور_روليس_كونديتيونالس_ريسيب` | `mbake.core.rules.conditionals.RECIPE` | ثابت |
| `مباك_كومبليتيونس_شيل_نوع_BASH` | `mbake.completions.ShellType.BASH` | ثابت |
| `مباك_كومبليتيونس_شيل_نوع_FISH` | `mbake.completions.ShellType.FISH` | ثابت |
| `مباك_كومبليتيونس_شيل_نوع_ZSH` | `mbake.completions.ShellType.ZSH` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_BLANK` | `mbake.utils.rule_context.BLANK` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_ENDEF` | `mbake.utils.rule_context.ENDEF` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_OTHER` | `mbake.utils.rule_context.OTHER` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_RULE` | `mbake.utils.rule_context.RULE` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_اسيجنمينت` | `mbake.utils.rule_context.ASSIGNMENT` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_تارجيت_فاريابل` | `mbake.utils.rule_context.TARGET_VARIABLE` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_ديريكتيف` | `mbake.utils.rule_context.DIRECTIVE` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_ديفين` | `mbake.utils.rule_context.DEFINE` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_ديفين_BODY` | `mbake.utils.rule_context.DEFINE_BODY` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_ريسيب` | `mbake.utils.rule_context.RECIPE` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_فونكتيون_CALL` | `mbake.utils.rule_context.FUNCTION_CALL` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_كومينت` | `mbake.utils.rule_context.COMMENT` | ثابت |
| `مباك_وتيلس_رول_كونتيكست_كونديتيونال` | `mbake.utils.rule_context.CONDITIONAL` | ثابت |
