using System;

namespace TareaLibros
{
    class Libros
    {
        // Propiedades
        public string Codigo { get; set; }
        public string Titulo { get; set; }
        public string Autor { get; set; }
        public int Anio { get; set; }
        public string Editorial { get; set; }
        public int NumeroPaginas { get; set; }

        // Constructor vacío
        public Libros() { }

        // Constructor con parámetros
        public Libros(string codigo, string titulo, string autor, int anio, string editorial, int numeroPaginas)
        {
            Codigo = codigo;
            Titulo = titulo;
            Autor = autor;
            Anio = anio;
            Editorial = editorial;
            NumeroPaginas = numeroPaginas;
        }

        // Devuelve los datos en una línea de texto (para el archivo)
        public string ALinea()
        {
            return Codigo + ";" + Titulo + ";" + Autor + ";" + Anio + ";" + Editorial + ";" + NumeroPaginas;
        }

        // Muestra los datos en pantalla
        public void Mostrar()
        {
            Console.WriteLine("Codigo:          " + Codigo);
            Console.WriteLine("Titulo:          " + Titulo);
            Console.WriteLine("Autor:           " + Autor);
            Console.WriteLine("Anio:            " + Anio);
            Console.WriteLine("Editorial:       " + Editorial);
            Console.WriteLine("No. de paginas:  " + NumeroPaginas);
        }
    }
}