# Принципы взаимодействия клиента и сервера.



## АВТОРИЗАЦИЯ

front->back:
{

    "login": string,
    "password": string
}

back->front 
{

    "status": bool,
    "session_hash": string,
    "apparats": [
        "apparat_id": integer,
        "maps": [
            "map_id": integer
        ]
    ]
}



## ПРОХОЖДЕНИЕ НОРМАТИВОВ

### ВЫБОР УПРАЖНЕНИЙ (ПЕРВАЯ ЗАГРУЗКА АППАРАТУРЫ)

front->back:
{

    "session_hash": string,
    "apparat_id": integer,
    "map_id": integer,
    "is_training": bool
}

back->front 
{

    "annotation": string, // текст шага
    "next_actions": [ // массив следующих действий
        {
            "block_id": integer, // id аппаратуры
            "elements": [
                "element_id": integer, // id элемента, который нужно подсветить
            ]
	}
    ],
    "blocks": [
        {
            "block_id": integer,
            "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до фотографии блока,
            "transform": {
                "width": integer, -- --> оригинальный размер фотографии блока в пикселях
                "height": integer, -- --> оригинальный размер фотографии блока в пикселях
            },
            "elements": [
                {
                    "element_id": integer,
                    "transform": {
                        "x": double precision, -- --> координата x относительно оригинальной width apparat_blocks в процентах
                        "y": double precision, -- --> координата y относительно оригинальной height apparat_blocks в процентах
                        "width": double precision, -- --> ширина относительно оригинальной width apparat_blocks в процентах
                        "height": double precision, -- --> высота относительно оригинальной height apparat_blocks в процентах
                    },
                    "position": {
                        "angle": integer, -- --> градусы
                        "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до оригинальной фотографии
                    }
                }
            ]
        }
    ]
}



### ШАГ

front->back:
{

    "session_hash": string,
    "element_id": integer
}


back->front: 
{

    "validation": bool, // флаг, определяющий правильность действия студента
    "annotation": string, // текст шага, если аннотация не изменилась -> "" 
    "stage_change": bool, // флаг смены stage (этапа)a
    "selected_element": {
        "element_id": integer, // id элемента, который нужно подсветить
        "position": {
            "angle": integer, -- --> градусы
            "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до оригинальной фотографии
        }
    },
    "actions": [ // массив ответных действий 
        {
	    "block_id": integer, // id аппаратуры
            "elements": [
                {
                    "element_id": integer, // id элемента, должного совершить ответное действие
                    "position": {
                        "angle": integer, -- --> градусы
                        "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до оригинальной фотографии
                    },
                }
            ],
            "cables": [
                {
                    "start_element_id": integer, -- --> block_elements -> head_cable
                    "end_element_id": integer, -- --> block_elements -> head_cable
                }
            ]
	}
    ],
    "steps": [ // массив следующих действий
        {
	    "block_id": integer, // id аппаратуры
            "elements": [
                {
                    "element_id": integer, // id элемента, который нужно подсветить
                }
            ]
        }
    ],
    "finish": bool // Завершена ли попытка
}

---

## РЕДАКТОР АППАРАТУРЫ

### ПЕРВЫЙ ЗАПРОС

front->back
{

    "session_hash": string,
    "operation": "connect",
}

back->front 
{

    "status": bool
}

### НАЗВАНИЕ АППАРАТУРЫ

front->back
{

    "session_hash": string,
    "apparat_name": string,
    "apparat_description": string,
    "operation": "addApparat",
}

back->front 
{

    "apparat_id": integer,
    "status": bool, // нет ли такое имя аппаратуры в БД: true - если добавление успешно, иначе - false
    "error": string
}

### ДОБАВЛЕНИЕ БЛОКА

front->back: 
{

    "session_hash": string,
    "apparat_id": integer,
    "block_name": string,
    "src": string,
    "operation": "addBlock",
}

back->front:
{

    "block_id": integer,
    "status": bool, // нет ли такого имя блока в БД: true - если добавление успешно, иначе - false
    "error": string
}

### ЗАГРУЗКА ЭЛЕМЕНТОВ ДЛЯ РЕДАКТОРА

front->back:
{

    "session_hash": string,
    "apparat_id": integer, 
    "block_id": integer, 
    "operation": "loadElements"
}

back->front:
```json
{
    "status": bool,
    "error": string,
    "src": string, # путь до фотки блока
    "elements": [
        "buttons": [
            {
                "id": integer,
                "original_src": text, // берём отсюда width и height
                "conditions": [
                    {
                        "condition_id": integer,
                        "is_new_condition": bool, // пустой ли выбранный массив состояний, редактировать доступные шаблоны нельзя, но можно добавлять
                        "condition_positions": [
                            {
                                "condition_group_id": integer,
                                "angle": integer, -- --> градусы
                                "order": integer, -- --> порядок переключения состояний
                                "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до оригинальной фотографии
                            }
                        ]
                    }
                ]
            }
        ],
        "levers": [...],
        "rotators": [...],
        "cables": [...],
        "bolts": [...],
        "jumpers": [...],
        "lights": [...], 
        "arrows": [...]
        ]
}
```

### ДОБАВЛЕНИЕ ЭЛЕМЕНТА ИЛИ КАБЕЛЯ НА БЛОК

front->back: 
{

    "session_hash": string,
    "apparat_id": integer,
    "block_id": integer,
    "element": {
        "element_id": integer,
        "x": double, // всё - относительно оригинального размера блока
	"y": double, // всё - относительно оригинального размера блока
        "width": double, // всё - относительно оригинального размера блока
        "height": double, // всё - относительно оригинального размера блока
        "src": string
    },
    "operation": "addElementToBlock"
}

back->front 
{

    "status": bool, // true - если добавление успешно, иначе - false
    "error": string
}

### ДОБАВЛЕНИЕ CONDITION

front->back: 
{

    "session_hash": string,
    "operation": "addCondition",
    "element_id": integer,
}

back->front 
{

    "condition_id": integer,
    "status": bool, // true - если добавление успешно, иначе - false
    "error": string
}

### ДОБАВЛЕНИЕ СОСТОЯНИЙ ЭЛЕМЕНТА

front->back: 
{

    "session_hash": string,
    "element_id": integer,

    "condition_id": integer,
    "positions": [
        "position": {
            "angle": integer, -- --> градусы
            "src": text, -- --> ОТНОСИТЕЛЬНЫЙ путь до оригинальной фотографии
        },
        "order": integer,
        "src": string,
    ],
    "operation": "addConditionPositions",
}

back->front 
{

    "status": bool, // true - если добавление успешно, иначе - false
    "error": string
}

### ДОБАВЛЕНИЕ ЭЛЕМЕНТА В НАБОР

front->back: 
{

    "session_hash": string,
    "element" {
        "type": string,
        "src": string
    }
}

back->front 
{

    "element_id": int,
    "status": bool, // нет ли такого имя блока в БД: true - если добавление успешно, иначе - false
    "error": string
}


---
---

#### ПРЕДЫДУЩАЯ ВЕРСИЯ КЛИЕНТ-СЕРВЕРНОГО ВЗАИМОДЕЙСТВИЯ:

front->back: (первое действие) 
{

	"session_id": string, // уникальный хэш-ключ студента, присваемый при авторизации (идентифицирует пользователя)
	"is_training": bool,
	"ex_id": integer // id норматива
}

front->back: (все остальные действия)
{

	"session_id": string, // уникальный хэш-ключ студента, присваемый при авторизации (идентифицирует пользователя)
	"apparat_id": integer, // id аппаратуры
	"id": integer, // id выбранного элемента
	"draggable": bool, // флаг возможности перемещения объекта (определяет наличие полей: current_value / left, top)
	"current_value": string, // состояние выбранного элемента
	"left": double, // относительное положение элемента от левого края картинки аппаратуры
	"top": double // относительное положение элемента от верхнего края картинки аппаратуры
}


back->front:

РЕЖИМ ТРЕННИРОВКИ: 
{

	"validation": bool, // флаг, определяющий правильность действия студента
	"has_action": bool, // флаг, определяющий наличие ответных действий (array_actions) со стороны аппаратуры
	"annotation": string, // текст шага
	"count_action": unsigned integer, // количество ответных действий
	"array_actions": [ // массив ответных действий
		{
		    "apparat_id": integer, // id аппаратуры
		    "action_id": integer, // id элемента, должного именить своё состояние	
		    "action_value": string // необходимое состояние action-элемента
		}, ...
	],
	"count_next": unsigned integer, // количество следующих действий
	"next_actions": [ // массив следующих действий
		{
		    "apparat_id": integer, // id аппаратуры
		    "next_id": integer, // id элемента, должного именить своё состояние
		    "draggable": bool, // флаг возможности перемещения объекта (определяет наличие полей: current_value / left, top)
		    "current_value": string, // состояние выбранного элемента
		    "left": double, // относительное положение элемента от левого края картинки аппаратуры
		    "top": double // относительное положение элемента от верхнего края картинки аппаратуры
		}, ...
	],
	"finish": bool // Завершена ли попытка
}

РЕЖИМ ТЕСТИРОВАНИЯ:
{

	"validation": bool, // флаг, определяющий правильность действия студента
	"has_action": bool, // флаг, определяющий наличие ответных действий (array_actions) со стороны аппаратуры
	"annotation": string, // текст шага
	"count_action": unsigned integer, // количество ответных действий
	"array_actions": [ // массив ответных действий
		{
			"apparat_id": integer, // id аппаратуры
			"action_id": integer, // id элемента, должного именить своё состояние
			"action_value": string // необходимое состояние action-элемента
		}, ...
	],
	"finish": bool, // Завершена ли попытка
	"failed": bool // Выбрасывание ошибки в случае, если пользователь сделал слишком много неправильных действий и стоит вывести сообщение об этом

}

## РЕДАКТОР НОРМАТИВОВ АППАРАТУРЫ

### Добавление нового норматива

front -> back

```json
{
 "operation": "addNewNorm",
 "equipment_id": 1,
 "name": "Приведение в первоначальное состояние"
}
```

back -> front

```json
{
 "norm_id": 11,
 "status": "OK"
}
```

### Изменение названия норматива

front -> back

```json
{
 "operation": "editNormName",
 "equipment_id": 1,
 "norm_id": 11,
 "name": "Приведение в другое состояние состояние"
}
```

back -> front

```json
{
 "status": "OK"
}
```



### Начальная конфигурация

front -> back

```json
{
 "operation": "setInitNormConfig",
 "equipment_id": 1,
 "norm_id": 2,    // id текущего норматива для выбранного оборудования
 "array_actions": [
                   {
                    "apparat_id": 2, 
                    "action_id": 2401, 
                    "action_value": "on"/12323,
                    "tag": "button"
                    },
                    {...}
                   ]
}
```

### Добавление шагов норматива

front -> back

```json
{
 "operation": "addNewStep", 
 "equipment_id": 1,
 "norm_id": 2,
 "step": 1,      // номер шага
 "order": false, // если order == true - значит важен порядок и нужно в параметре sub_step передать номер шага, либо передавать все шаги последовательно
 "sub_steps": [
      {
        "sub_step": 0,
        "action_id": 11012,
        "current_value": "on",
      },
      {
        "sub_step": 1,
        "action_id": 1019,
        "current_value": "off"
      },
      {...} 
 ],
 "array_actions": [
       {
           "apparat_id": 2, 
           "action_id": 2401, 
           "action_value": "on"/12323,
           "tag": "button"
       },
       {...}
   ],
   "annotation": "Нажать кнопку Выкл.Зв. на упаковке ЩКНЧ2."
}
```


### Изменение норматива

front -> back

```json
{
 "operation": "editNorm", 
 "equipment_id": 1,
 "norm_id": 2,
 "step": 1,      // номер шага
 "order": false, // если order == true - значит важен порядок и нужно в параметре sub_step передать номер шага, либо передавать все шаги последовательно
 "sub_steps": [
      {
        "sub_step": 0,
        "action_id": 11012,
        "current_value": "on",
      },
      {
        "sub_step": 1,
        "action_id": 1019,
        "current_value": "off"
      },
      {...} 
 ],
 "array_actions": [
       {
           "apparat_id": 2, 
           "action_id": 2401, 
           "action_value": "on"/12323,
           "tag": "button"
       },
       {...}
   ],
   "annotation": "Нажать кнопку Выкл.Зв. на упаковке ЩКНЧ2."
}
```
