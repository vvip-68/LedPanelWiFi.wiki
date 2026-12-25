# Работа с GitHub Wiki

GitHub Wiki — отдельный Git-репозиторий проекта: `https://github.com/vvip-68/LedPanelWiFi.wiki.git`.
Рабочая копия находится рядом с основным проектом: `D:\DIY\Arduino\Projects\LedPanelWiFi.wiki`.
Все команды ниже выполняются в PowerShell.

## Первичное получение репозитория

Клонировать Wiki нужно один раз из папки `D:\DIY\Arduino\Projects`:

```powershell
git clone https://github.com/vvip-68/LedPanelWiFi.wiki.git .\LedPanelWiFi.wiki
```

Если папка уже существует, не клонируйте поверх неё. Проверьте её remote и обновите:

```powershell
git -C 'D:\DIY\Arduino\Projects\LedPanelWiFi.wiki' remote -v
git -C 'D:\DIY\Arduino\Projects\LedPanelWiFi.wiki' pull --ff-only origin master
```

## Получить последние изменения

Перед редактированием перейдите в репозиторий Wiki и выполните fast-forward pull:

```powershell
$wiki = 'D:\DIY\Arduino\Projects\LedPanelWiFi.wiki'
git -C $wiki status --short
git -C $wiki pull --ff-only origin master
```

Если в рабочей копии есть незакоммиченные изменения, сначала сохраните их отдельным коммитом или разберите вручную. Не используйте принудительный сброс (`reset --hard`): он удаляет локальные изменения.

## Редактировать страницы и изображения

Добавляйте и редактируйте страницы (`*.md`) и изображения непосредственно в `D:\DIY\Arduino\Projects\LedPanelWiFi.wiki`. Для изображений используйте относительные пути внутри этого репозитория, например:

```markdown
![Описание](images/external/270fffaffaba4d18.png)
```

Добавьте файл изображения в соответствующую папку репозитория Wiki и ссылайтесь на него относительным путём. Тогда изображение будет храниться и публиковаться вместе со страницей.

Не редактируйте зеркало Wiki в `LedPanelWiFi\wiki`: рабочая копия находится в отдельном соседнем репозитории. Коммиты основного проекта и коммиты Wiki независимы.

## Опубликовать изменения

Проверьте изменения, подготовьте файлы, создайте коммит и отправьте его в Wiki:

```powershell
$wiki = 'D:\DIY\Arduino\Projects\LedPanelWiFi.wiki'
git -C $wiki status --short
git -C $wiki add -A
git -C $wiki diff --cached
```

Просмотрите diff и убедитесь, что в коммит попали только нужные изменения. В старых страницах Wiki могут быть пробелы в конце строк, используемые Markdown для переноса строки; не удаляйте их массово при редактировании.

После проверки diff создайте коммит и отправьте его:

```powershell
git -C $wiki commit -m 'Update Wiki'
if ($LASTEXITCODE -ne 0) { throw 'Не удалось создать коммит Wiki.' }
git -C $wiki push origin master
if ($LASTEXITCODE -ne 0) { throw 'Не удалось отправить изменения в GitHub Wiki.' }
```

Для отправки необходим GitHub-доступ с правом записи в Wiki. Публикация выполняется только командой `git push` из репозитория `LedPanelWiFi.wiki`; `git push` из основного репозитория отправляет только код проекта.

Если отправка отклонена, потому что в удалённой Wiki появились новые коммиты, сначала сохраните локальные изменения коммитом и убедитесь, что рабочая копия чистая. Затем обновите локальную ветку поверх удалённой и повторите отправку:

```powershell
git -C $wiki pull --rebase origin master
```

При конфликте разрешите его в указанных файлах, добавьте исправленные файлы через `git add`, продолжите командой `git -C $wiki rebase --continue`, а после успешного rebase выполните `git -C $wiki push origin master`.
