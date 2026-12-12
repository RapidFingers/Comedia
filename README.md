# Comedia — порт Nimedia на Convulsions

Библиотека `Graphics/Nimedia` (Nim, 9 092 строки, 13 модулей, три GPU-бэкенда)
перенесена на язык Convulsions в каталог `Graphics/Comedia`.

Порт охватывает слой, не зависящий от драйвера: типы и описания ресурсов,
математику, раскладку и упаковку униформ, запись команд, публичный API с его
проверками, контракт бэкенда. Бэкендов два:

* `akReference` — эталонный, исполняет команды на CPU: очистка, resolve,
  счётчики, чтение текстуры, растеризации нет;
* `akDirect3D11` — настоящий Direct3D 11 через `{.dynlib.}`: устройство и
  цепочка обмена (окно даёт Cowindow), компиляция HLSL (`D3DCompile`),
  input layout, состояния растеризатора и глубины, константный буфер,
  SRV/DSV, команды `bind`/`draw`, `Present`, чтение кадра через staging.

## Сборка и запуск примеров

```powershell
# из каталога Graphics/Comedia
..\..\Langs\Convulsions\bin\cvn.exe build examples/frame.conv -o build/frame.exe `
  --path=src --path=..\..\Langs\Convulsions\stdlib
build\frame.exe

..\..\Langs\Convulsions\bin\cvn.exe build examples/cube.conv -o build/cube.exe `
  --library=cowindow=..\Cowindow `
  --path=src --path=..\..\Langs\Convulsions\stdlib --release --gui
build\cube.exe
```

`--release --gui` для примера с окном: `--release` даёт `-O2`, `--gui` — Windows
GUI-подсистему (`-mwindows`) без консольного окна.

Первый `--path` — корень библиотеки (`src`), второй — стандартная библиотека
Convulsions: первое вхождение `--path` заменяет пути по умолчанию.
`--library=cowindow=...` подключает окно: у Cowindow внутренние импорты
канонизируются как `cowindow/*`.

Примеры:

* `frame.conv` — эталонный бэкенд, полный кадр: два буфера, пайплайн,
  текстура, сэмплер, униформа, 9 команд, чтение цели, сводка памяти;
* `cube.conv` — вращающийся текстурированный куб на Direct3D 11 в окне
  Cowindow: шейдеры, input layout, куб 24 вершины/36 индексов, шахматная
  текстура 8×8, MVP-матрица, вращение до закрытия окна, чтение центрального
  пикселя.

## Состав

| Файл | Строк | Что это | Откуда |
|---|---|---|---|
| `src/comedia/types.conv` | ~560 | API, форматы, описания ресурсов, команда, проверки | `gfx/types.nim` |
| `src/comedia/math.conv` | ~420 | `Vec2/3/4`, `Mat4`, `Quat`, проекции, кватернионы | `gfx/math.nim` |
| `src/comedia/uniforms.conv` | ~330 | `UniformLayout`, `UniformEntry`, `packUniforms` | `gfx/api.nim`, раздел униформ |
| `src/comedia/backend.conv` | ~150 | контракт бэкенда: `BackendDevice` + `BackendOps` | `gfx/backend.nim` |
| `src/comedia/reference.conv` | ~720 | эталонный бэкенд: слоты, очистка, resolve, счётчики, чтение | `gfx/backends/d3d11/backend.nim` по смыслу |
| `src/comedia/d3d11.conv` | ~1450 | Direct3D 11: устройство, swapchain, шейдеры, состояния, draw, present | `directx/d3d_core.nim`, `gfx/backends/d3d11/backend.nim` |
| `src/comedia/api.conv` | ~400 | устройство, ресурсы, кадр, проверки, выбор бэкенда | `gfx/api.nim` |
| `src/comedia/commands.conv` | ~290 | командный буфер, запись, `submit` | `gfx/commands.nim` |
| `src/comedia.conv` | 40 | точка входа, реэкспорт | `nimmedia.nim` |
| `examples/frame.conv` | ~170 | кадр на эталонном бэкенде | `examples/demo_common.nim` по смыслу |
| `examples/cube.conv` | ~250 | вращающийся куб на D3D11 в окне Cowindow | — |

## Direct3D 11: что сделано

Импортируются `D3D11CreateDevice`, `D3D11CreateDeviceAndSwapChain` и
`D3DCompile`; методы COM вызываются через vtable (`ptrAt[pointer](vtbl, N)` и
`cast[Fn](слот)`).

**Работает** (проверено запуском): создание устройства и цепочки обмена под
HWND окна Cowindow, текстуры и представления (RTV/SRV/DSV), очистка цвета и
глубины, `CopyResource`/`Map`/`Unmap` для чтения кадра, буферы, сэмплеры,
компиляция HLSL в байткод (`D3DCompile` → `CreateVertexShader`/
`CreatePixelShader`), `CreateInputLayout`, состояния растеризатора и глубины,
константный буфер с обновлением на кадр, привязка шейдеров/буферов/текстур,
`Draw` и `DrawIndexed`, `Present`, `ResizeBuffers`.

**Слоты vtable — главная ловушка.** `ID3D11DeviceContext` наследует
`ID3D11DeviceChild`, поэтому методы контекста начинаются с 7, а не с 3;
`ClearRenderTargetView` — 50, `CopyResource` — 47, `Map` — 14, `Present` — 8
у цепочки обмена. Номера вынесены в константы и сверены на живом драйвере:
ошибка в номере не даёт ошибки компиляции, она даёт падение.

**Чего нет:** текстур глубины с трафаретом в полном объёме (DSV создаётся,
очистка глубины есть), мультисэмплинга, блендинга (состояние не задаётся —
D3D11 берёт выключенный по умолчанию), вычислений на GPU.

## Проверено

* `frame.conv`: 9 команд, очистка `rgb(0.2, 0.4, 0.6)` даёт байты
  `51, 102, 153, 255`, `memoryStats` — 2 буфера и 48 байт;
* `cube.conv` рисует вращающийся текстурированный куб: при чтении кадра
  центр даёт `rgb(137, 119, 132)`, а не цвет очистки `rgb(20, 23, 31)`;
  окно живёт до закрытия и завершается с кодом 0 по `WM_CLOSE`.

**Слот `PSSetShader` был главной ошибкой отрисовки.** Сначала константа
стояла на 16, и пиксельный шейдер не привязывался: `Draw`/`DrawIndexed`
проходили без ошибок и без падений, очистка работала, а кадр оставался
цветом очистки. По `d3d11.h` порядок после `Unmap` (15) такой:
`PSSetConstantBuffers` — 16, `IASetInputLayout` — 17, а `PSSetShader` — 9.
Ошибку нашли контрольной пробой на голом D3D11 через ctypes на Python:
с `PSSetShader` = 9 треугольник сразу дал пиксель `255, 0, 0`.

`Present` может вернуть `DXGI_STATUS_OCCLUDED` (`0x087A0001`), если окно
перекрыто или свёрнуто; это статус, а не ошибка, и бэкенд его пропускает.

Проверялось на Windows, `cvn 0.31.0`, `gcc` 11.1.0 (mingw-w64 x86_64).
