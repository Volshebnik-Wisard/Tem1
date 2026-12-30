# Tem1
USE YourDatabase;
GO

CREATE OR ALTER PROCEDURE dbo.GenerateHierarchyRows
    @RowCount    INT = 100,   -- сколько строк сгенерировать всего
    @MaxDepth    INT = 4,     -- максимальная глубина иерархии (1 = только корни)
    @TypeCount   INT = 3,     -- сколько типов в массиве ('тип 1'..'тип N')
    @Seed        INT = NULL,  -- seed для воспроизводимости (NULL = случайно)
    @FlatPercent INT = 15     -- % строк без иерархии (Hierarchy = NULL)
AS
BEGIN
    SET NOCOUNT ON;

    -- ============================================================
    -- 0. НОРМАЛИЗАЦИЯ ПАРАМЕТРОВ
    -- ============================================================
    IF @RowCount  < 0   SET @RowCount  = 0;
    IF @MaxDepth  < 1   SET @MaxDepth  = 1;
    IF @TypeCount < 1   SET @TypeCount = 1;
    IF @TypeCount > 50  SET @TypeCount = 50;
    IF @FlatPercent < 0 SET @FlatPercent = 0;
    IF @FlatPercent > 100 SET @FlatPercent = 100;

    IF @Seed IS NOT NULL
        DECLARE @dummy FLOAT = RAND(@Seed);

    -- ============================================================
    -- 1. БУФЕР РЕЗУЛЬТАТА
    --    Сюда пишутся строки по мере генерации.
    --    RowNo — порядковый номер для стабильной сортировки в SELECT.
    -- ============================================================
    DECLARE @Result TABLE
    (
        RowNo     INT IDENTITY(1,1) PRIMARY KEY,
        Hierarchy NVARCHAR(200) NULL,   -- столбец "№"
        Name      NVARCHAR(50)  NULL,   -- столбец "Название"
        Means     NVARCHAR(50)  NULL,   -- столбец "Означает"
        Number    INT           NULL    -- столбец "Число"
    );

    -- ============================================================
    -- 2. АЛФАВИТ ДЛЯ ГЕНЕРАЦИИ ХВОСТОВ (8 символов)
    --    Меняете здесь — меняется алфавит во всех хвостах
    --    (Name, Means, плоские строки).
    --    ВАЖНО: DATALENGTH/2 — корректная длина для NVARCHAR.
    -- ============================================================
    DECLARE @Alpha    NVARCHAR(8) = N'12АБ3456';
    DECLARE @AlphaLen INT = DATALENGTH(@Alpha) / 2;

    -- ============================================================
    -- 3. МАССИВ ТИПОВ
    --    Заполняется динамически: 'тип 1', 'тип 2', ..., 'тип N'.
    --    Id     — старшинство (1 = самый старший).
    --    MinDepth — минимальная глубина, на которой тип уже появлялся.
    --    Используется в правиле "тип 1 не может быть глубже типа 2".
    -- ============================================================
    DECLARE @Types TABLE
    (
        Id       INT PRIMARY KEY,
        Label    NVARCHAR(20) NOT NULL,
        MinDepth INT NOT NULL DEFAULT 1
    );

    DECLARE @t INT = 1;
    WHILE @t <= @TypeCount
    BEGIN
        INSERT INTO @Types(Id, Label, MinDepth)
        VALUES (@t, N'тип ' + CAST(@t AS NVARCHAR(10)), 1);
        SET @t += 1;
    END

    -- ============================================================
    -- 4. ОЧЕРЕДЬ ОБХОДА ДЕРЕВА (BFS)
    --    Каждая запись — узел, для которого нужно сгенерировать детей.
    --    Path — иерархический путь ('1.2.1.'), Depth — его глубина.
    -- ============================================================
    DECLARE @Queue TABLE
    (
        Id    INT IDENTITY(1,1) PRIMARY KEY,
        Path  NVARCHAR(200),
        Depth INT
    );

    DECLARE @RootIdx   INT = 0;   -- счётчик корней (1., 2., 3., ...)
    DECLARE @Generated INT = 0;   -- сколько строк уже записано в @Result

    -- ============================================================
    -- 5. ГЛАВНЫЙ ЦИКЛ
    --    Крутится, пока не наберём @RowCount строк.
    --    Внутри:
    --      5.1. С шансом @FlatPercent — плоская строка (Hierarchy = NULL)
    --      5.2. Иначе — корень нового дерева + BFS по его детям
    -- ============================================================
    WHILE @Generated < @RowCount
    BEGIN

        -- ========================================================
        -- 5.1. ВЕТКА "ПЛОСКАЯ СТРОКА БЕЗ ИЕРАРХИИ"
        --      Срабатывает с вероятностью @FlatPercent %.
        --      Здесь заполняются ВСЕ 4 столбца для строки без дерева.
        -- ========================================================
        IF ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % 100 < @FlatPercent
        BEGIN
            -- ---------- СТОЛБЕЦ "Название" (плоская строка) ----------
            -- Формат: '<тип> - <8 случайных символов из @Alpha>'
            -- Тип выбирается случайно из @Types.
            DECLARE @FlatTypeLabel NVARCHAR(20);
            SELECT TOP 1 @FlatTypeLabel = Label FROM @Types ORDER BY NEWID();

            DECLARE @FlatTail NVARCHAR(8) = N'';
            DECLARE @fi INT = 1;
            WHILE @fi <= 8
            BEGIN
                SET @FlatTail = @FlatTail + SUBSTRING(@Alpha,
                    1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
                SET @fi += 1;
            END
            DECLARE @FlatName NVARCHAR(50) = @FlatTypeLabel + N' - ' + @FlatTail;
            -- -------------------------------------------------------

            -- ---------- СТОЛБЕЦ "Означает" (плоская строка) ----------
            -- Формат: 'doc - <8 случайных символов из @Alpha>'
            DECLARE @FlatDocTail NVARCHAR(8) = N'';
            SET @fi = 1;
            WHILE @fi <= 8
            BEGIN
                SET @FlatDocTail = @FlatDocTail + SUBSTRING(@Alpha,
                    1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
                SET @fi += 1;
            END
            DECLARE @FlatMeans NVARCHAR(50) = N'doc - ' + @FlatDocTail;
            -- -------------------------------------------------------

            -- ---------- СТОЛБЕЦ "Число" (плоская строка) ----------
            -- Равномерно 1..50 (для плоских строк глубина = 0,
            -- поэтому привязки к глубине нет).
            DECLARE @FlatNum INT = 1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % 50;
            -- -------------------------------------------------------

            -- ---------- СТОЛБЕЦ "№" (плоская строка) ----------
            -- Всегда NULL (нет иерархии).
            INSERT INTO @Result(Hierarchy, Name, Means, Number)
            VALUES (NULL, @FlatName, @FlatMeans, @FlatNum);
            -- -------------------------------------------------------

            SET @Generated += 1;
            CONTINUE;
        END

        -- ========================================================
        -- 5.2. ВЕТКА "КОРЕНЬ НОВОГО ДЕРЕВА"
        --      Создаём строку глубины 1: Path = '1.', '2.', ...
        -- ========================================================
        SET @RootIdx += 1;
        DECLARE @Path  NVARCHAR(200) = CAST(@RootIdx AS NVARCHAR(10)) + N'.';
        DECLARE @Depth INT = 1;

        -- ---------- СТОЛБЕЦ "Название" (корень) ----------
        -- Выбор типа по правилу старшинства:
        -- запрещён, если более младший тип (Id > t.Id) уже спустился
        -- на глубину < @Depth (для корня это невозможно, но условие общее).
        DECLARE @TypeId INT, @TypeLabel NVARCHAR(20);
        SELECT TOP 1 @TypeId = Id, @TypeLabel = Label
        FROM @Types t
        WHERE NOT EXISTS (
            SELECT 1 FROM @Types t2
            WHERE t2.Id > t.Id AND t2.MinDepth < @Depth
        )
        ORDER BY NEWID();

        IF @TypeId IS NULL
            SELECT TOP 1 @TypeId = Id, @TypeLabel = Label FROM @Types ORDER BY NEWID();

        UPDATE @Types
        SET MinDepth = CASE WHEN @Depth < MinDepth THEN @Depth ELSE MinDepth END
        WHERE Id = @TypeId;

        -- Хвост из 8 символов
        DECLARE @Tail NVARCHAR(8) = N'';
        DECLARE @i INT = 1;
        WHILE @i <= 8
        BEGIN
            SET @Tail = @Tail + SUBSTRING(@Alpha,
                1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
            SET @i += 1;
        END
        DECLARE @Name NVARCHAR(50) = @TypeLabel + N' - ' + @Tail;
        -- -------------------------------------------------------

        -- ---------- СТОЛБЕЦ "Означает" (корень) ----------
        -- Формат: 'doc - <8 случайных символов из @Alpha>'
        DECLARE @DocTail NVARCHAR(8) = N'';
        SET @i = 1;
        WHILE @i <= 8
        BEGIN
            SET @DocTail = @DocTail + SUBSTRING(@Alpha,
                1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
            SET @i += 1;
        END
        DECLARE @Means NVARCHAR(50) = N'doc - ' + @DocTail;
        -- -------------------------------------------------------

        -- ---------- СТОЛБЕЦ "Число" (корень) ----------
        -- Зависимость от глубины:
        --   @pOne — вероятность, что число = 1.
        --   На глубине 1 → ~95%, на глубине @MaxDepth → ~15%.
        --   Если не 1 — число 2..50 с уклоном к меньшим.
        DECLARE @pOne FLOAT = CASE
            WHEN @MaxDepth = 1 THEN 0.5
            ELSE 0.95 - 0.8 * (@Depth - 1) / (@MaxDepth - 1)
        END;
        IF @pOne < 0.1 SET @pOne = 0.1;

        DECLARE @Num INT;
        IF RAND() < @pOne
            SET @Num = 1;
        ELSE
        BEGIN
            DECLARE @r FLOAT = RAND();
            SET @Num = 2 + CAST(FLOOR(POWER(@r, 1.5) * 48.0) AS INT);
            IF @Num > 50 SET @Num = 50;
        END
        -- -------------------------------------------------------

        -- ---------- СТОЛБЕЦ "№" (корень) ----------
        -- @Path уже сформирован выше: '1.', '2.', ...
        INSERT INTO @Result(Hierarchy, Name, Means, Number)
        VALUES (@Path, @Name, @Means, @Num);
        -- -------------------------------------------------------

        SET @Generated += 1;

        -- Если дерево может быть глубже — ставим корень в очередь
        IF @MaxDepth > 1
            INSERT INTO @Queue(Path, Depth) VALUES (@Path, @Depth);

        -- ========================================================
        -- 5.3. BFS ПО ДЕТЯМ ТЕКУЩЕГО ДЕРЕВА
        --      Для каждого узла из очереди генерируем @ChildCount детей.
        -- ========================================================
        WHILE EXISTS (SELECT 1 FROM @Queue) AND @Generated < @RowCount
        BEGIN
            -- Достаём следующий узел из очереди
            DECLARE @CurId INT;
            SELECT TOP 1 @CurId = Id FROM @Queue ORDER BY Id;

            DECLARE @CurPath NVARCHAR(200), @CurDepth INT;
            SELECT @CurPath = Path, @CurDepth = Depth FROM @Queue WHERE Id = @CurId;
            DELETE FROM @Queue WHERE Id = @CurId;

            IF @CurDepth >= @MaxDepth CONTINUE;

            -- ---------- КОЛИЧЕСТВО ДЕТЕЙ (ветвление) ----------
            -- Управляет тем, сколько строк будет на следующем уровне.
            -- Глубина 1 → 2..3 ребёнка ("3 материнки")
            -- Глубина 2 → 1 (редко 2) ("1 текстолит")
            -- Глубже   → 1 (очень редко 2)
            DECLARE @ChildCount INT;
            IF @CurDepth = 1
                SET @ChildCount = 2 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % 2;
            ELSE IF @CurDepth = 2
                SET @ChildCount = 1 + CASE WHEN ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % 100 < 15 THEN 1 ELSE 0 END;
            ELSE
                SET @ChildCount = 1 + CASE WHEN ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % 100 < 10 THEN 1 ELSE 0 END;
            -- -------------------------------------------------------

            DECLARE @c INT = 1;
            WHILE @c <= @ChildCount AND @Generated < @RowCount
            BEGIN

                -- ---------- СТОЛБЕЦ "№" (ребёнок) ----------
                -- Формируем путь: родительский + номер ребёнка + '.'
                -- Пример: '2.' + '1' + '.' = '2.1.'
                DECLARE @ChildPath  NVARCHAR(200) = @CurPath + CAST(@c AS NVARCHAR(10)) + N'.';
                DECLARE @ChildDepth INT = @CurDepth + 1;
                -- ---------------------------------------------------

                -- ---------- СТОЛБЕЦ "Название" (ребёнок) ----------
                -- Правило старшинства то же: тип запрещён, если более
                -- младший тип уже спустился на глубину < @ChildDepth.
                DECLARE @CTypeId INT, @CTypeLabel NVARCHAR(20);
                SELECT TOP 1 @CTypeId = Id, @CTypeLabel = Label
                FROM @Types t
                WHERE NOT EXISTS (
                    SELECT 1 FROM @Types t2
                    WHERE t2.Id > t.Id AND t2.MinDepth < @ChildDepth
                )
                ORDER BY NEWID();

                IF @CTypeId IS NULL
                BEGIN
                    -- Все допустимые типы запрещены — берём любой,
                    -- но НЕ обновляем MinDepth (правило не нарушаем).
                    SELECT TOP 1 @CTypeId = Id, @CTypeLabel = Label
                    FROM @Types ORDER BY NEWID();
                END
                ELSE
                BEGIN
                    UPDATE @Types
                    SET MinDepth = CASE WHEN @ChildDepth < MinDepth THEN @ChildDepth ELSE MinDepth END
                    WHERE Id = @CTypeId;
                END

                DECLARE @CTail NVARCHAR(8) = N'';
                SET @i = 1;
                WHILE @i <= 8
                BEGIN
                    SET @CTail = @CTail + SUBSTRING(@Alpha,
                        1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
                    SET @i += 1;
                END
                DECLARE @CName NVARCHAR(50) = @CTypeLabel + N' - ' + @CTail;
                -- ---------------------------------------------------

                -- ---------- СТОЛБЕЦ "Означает" (ребёнок) ----------
                DECLARE @CDocTail NVARCHAR(8) = N'';
                SET @i = 1;
                WHILE @i <= 8
                BEGIN
                    SET @CDocTail = @CDocTail + SUBSTRING(@Alpha,
                        1 + ABS(CAST(CHECKSUM(NEWID()) AS BIGINT)) % @AlphaLen, 1);
                    SET @i += 1;
                END
                DECLARE @CMeans NVARCHAR(50) = N'doc - ' + @CDocTail;
                -- ---------------------------------------------------

                -- ---------- СТОЛБЕЦ "Число" (ребёнок) ----------
                -- Та же формула, что и для корня, но с @ChildDepth.
                DECLARE @CpOne FLOAT = CASE
                    WHEN @MaxDepth = 1 THEN 0.5
                    ELSE 0.95 - 0.8 * (@ChildDepth - 1) / (@MaxDepth - 1)
                END;
                IF @CpOne < 0.1 SET @CpOne = 0.1;

                DECLARE @CNum INT;
                IF RAND() < @CpOne
                    SET @CNum = 1;
                ELSE
                BEGIN
                    DECLARE @Cr FLOAT = RAND();
                    SET @CNum = 2 + CAST(FLOOR(POWER(@Cr, 1.5) * 48.0) AS INT);
                    IF @CNum > 50 SET @CNum = 50;
                END
                -- ---------------------------------------------------

                INSERT INTO @Result(Hierarchy, Name, Means, Number)
                VALUES (@ChildPath, @CName, @CMeans, @CNum);
                SET @Generated += 1;

                -- Если ещё не достигли максимальной глубины — в очередь
                IF @ChildDepth < @MaxDepth
                    INSERT INTO @Queue(Path, Depth) VALUES (@ChildPath, @ChildDepth);

                SET @c += 1;
            END
        END
    END

    -- ============================================================
    -- 6. ВЫВОД РЕЗУЛЬТАТА
    --    Сортировка по RowNo — сохраняет порядок генерации
    --    (корень, его дети, затем следующий корень и т.д.).
    -- ============================================================
    SELECT Hierarchy, Name, Means, Number
    FROM @Result
    ORDER BY RowNo;
END
GO
