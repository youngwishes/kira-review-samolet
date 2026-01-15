# Code review automation
# https://github.com/danger/danger
#
# Policy:
# 1. Use `warn` for all things that are important, but not related to code.
#    So it will be possible to fix these issues without creating new commits
# 2. Use `failure` for all things that are important and are related to code.
#    So people will have to create new commits to address these issues.
# 3. Place `failure`s after all `warn` rules
#    to collect maximum amount of issues in a code review comment
#
# Runtime:
# Note, that this script is executed inside a docker container,
# and we tend to use the full path. The same as in Dockerfile.
# In case you just want to copy this file, then deal with paths.

# Welcome message:
message(
  "Прежде чем твой код посмотрит живой человек, я тут, чтобы помочь тебе.

  Убедись, что ты ознакомился с принятым в команде [код-стайлом](https://git.samoletgroup.ru/bu_samolet_plus/commercial_block/website_samolet_ru/smltru-django-backend-style-guide)
  и процессом работы с [мерж-реквестами](https://wiki.samoletgroup.ru/spaces/SMLTRU/pages/139111483/%D0%9F%D0%BE%D0%B4%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%BA%D0%B0+%D0%B8+%D0%B2%D1%8B%D0%BF%D1%83%D1%81%D0%BA+%D1%80%D0%B5%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2+samolet.ru).

  Если кратко:
  - Критические ошибки надо обязательно исправить, иначе CI не пропустит
  - Предупреждения тоже нужно править, но есть редкие исключения, когда можно оставить как есть

  Если ревьюер увидит неисправленные предупреждения, он спросит у тебя, почему они остались.

  Если возникнут вопросы:
  1. Сначала почитай документацию: https://github.com/wemake-services/kira-review
  2. Сразу пиши своему тим-лиду или старшему разработчику.
  3. Обязательно дай знать, если что-то не работает или непонятно.

  Удачи!"
)
kira_review_folder = File.join(ENV.fetch("CI_PROJECT_DIR"), "kira_review")

def import_dangerfile_if_exists(env_var_name, folder)
  localfile = ENV.fetch(env_var_name, "").strip
  return if localfile.empty?

  absolute_path = File.join(folder, localfile)
  puts "Found local Dangerfile: #{localfile}"
  danger.import_dangerfile(path: absolute_path)
end

import_dangerfile_if_exists("DANGER_ENV", kira_review_folder)
