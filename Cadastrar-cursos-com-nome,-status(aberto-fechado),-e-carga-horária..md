```java
    @Test
    public void cadastrarCurso() {
        CursoDao cursoDao = new CursoDao(conexao);
        ProfessorDao professorDao = new ProfessorDao(conexao);

        Professor professor = professorDao.consultarPorId(4);

        String nome = "Matemática";
        int cargaHoraria = 60;
        StatusCurso status = StatusCurso.ABERTO;

        Curso novoCurso = new Curso(nome, cargaHoraria, status, professor);

        int retorno = cursoDao.cadastrar(novoCurso);

        assertTrue(retorno > 0);
    }
```