using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static List<string> nomes = new List<string>();
    static List<string> grupos = new List<string>();
    static List<double> cargas = new List<double>();
    static List<int> repeticoes = new List<int>();

    static void Main()
    {
        int opcao;
        do
        {
            Console.WriteLine("SISTEMA DE TREINO");
            Console.WriteLine("1 - Adicionar exercício");
            Console.WriteLine("2 - Listar exercícios");
            Console.WriteLine("3 - Buscar exercício por nome");
            Console.WriteLine("4 - Filtrar por grupo muscular");
            Console.WriteLine("5 - Calcular carga total do treino");
            Console.WriteLine("6 - Exibir exercício mais pesado");
            Console.WriteLine("7 - Remover exercício");
            Console.WriteLine("0 - Sair");
            Console.Write("Escolha uma opção: ");

            if (!int.TryParse(Console.ReadLine(), out opcao))
            {
                Console.WriteLine("Opção inválida! Pressione Enter para continuar...");
                Console.ReadLine();
                continue;
            }

            Console.Clear();

            switch (opcao)
            {
                case 1: AdicionarExercicio(); break;
                case 2: ListarExercicios(); break;
                case 3: BuscarPorNome(); break;
                case 4: FiltrarPorGrupo(); break;
                case 5: CalcularCargaTotal(); break;
                case 6: ExibirMaisPesado(); break;
                case 7: RemoverExercicio(); break;
                case 0: Console.WriteLine("Saindo do sistema..."); break;
                default:
                    Console.WriteLine("Opção inválida! Pressione Enter para continuar...");
                    Console.ReadLine();
                    break;
            }

        } while (opcao != 0);
    }

    static void AdicionarExercicio()
    {
        Console.WriteLine("ADICIONAR EXERCÍCIO");
        Console.Write("Nome: ");
        string nome = Console.ReadLine();
        if (string.IsNullOrWhiteSpace(nome))
        {
            Console.WriteLine("Nome inválido! Pressione Enter para voltar ao menu...");
            Console.ReadLine();
            return;
        }

        Console.Write("Grupo muscular: ");
        string grupo = Console.ReadLine();
        if (string.IsNullOrWhiteSpace(grupo))
        {
            Console.WriteLine("Grupo inválido! Pressione Enter para voltar ao menu...");
            Console.ReadLine();
            return;
        }

        Console.Write("Carga (kg): ");
        if (!double.TryParse(Console.ReadLine(), out double carga) || carga < 0)
        {
            Console.WriteLine("Carga inválida! Pressione Enter para voltar ao menu...");
            Console.ReadLine();
            return;
        }

        Console.Write("Repetições: ");
        if (!int.TryParse(Console.ReadLine(), out int repeticao) || repeticao < 1)
        {
            Console.WriteLine("Repetições inválidas! Pressione Enter para voltar ao menu...");
            Console.ReadLine();
            return;
        }

        nomes.Add(nome);
        grupos.Add(grupo);
        cargas.Add(carga);
        repeticoes.Add(repeticao);

        Console.WriteLine($"\nExercício '{nome}' adicionado com sucesso!");
        Console.WriteLine("Pressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void ListarExercicios()
    {
        Console.WriteLine("LISTA DE EXERCÍCIOS");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            for (int i = 0; i < nomes.Count; i++)
            {
                Console.WriteLine($"{i + 1}. {nomes[i]} | Grupo: {grupos[i]} | Carga: {cargas[i]} kg | Repetições: {repeticoes[i]}");
            }
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void BuscarPorNome()
    {
        Console.WriteLine("BUSCAR EXERCÍCIO");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            Console.Write("Digite o nome do exercício: ");
            string busca = Console.ReadLine();
            int index = nomes.FindIndex(n => n.Equals(busca, StringComparison.OrdinalIgnoreCase));
            if (index == -1)
            {
                Console.WriteLine("Exercício não encontrado.");
            }
            else
            {
                Console.WriteLine($"Nome: {nomes[index]}");
                Console.WriteLine($"Grupo: {grupos[index]}");
                Console.WriteLine($"Carga: {cargas[index]} kg");
                Console.WriteLine($"Repetições: {repeticoes[index]}");
            }
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void FiltrarPorGrupo()
    {
        Console.WriteLine("FILTRAR POR GRUPO MUSCULAR");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            Console.Write("Digite o grupo muscular: ");
            string grupoBusca = Console.ReadLine();

            var resultados = nomes
                .Select((nome, i) => new { Nome = nome, Grupo = grupos[i] })
                .Where(x => x.Grupo.Equals(grupoBusca, StringComparison.OrdinalIgnoreCase))
                .ToList();

            if (resultados.Count == 0)
            {
                Console.WriteLine("Nenhum exercício encontrado para esse grupo.");
            }
            else
            {
                Console.WriteLine($"\nExercícios do grupo {grupoBusca}:");
                foreach (var ex in resultados)
                {
                    Console.WriteLine($"- {ex.Nome}");
                }
            }
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void CalcularCargaTotal()
    {
        Console.WriteLine("CARGA TOTAL DO TREINO");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            double total = cargas.Sum();
            Console.WriteLine($"A carga total de todos os exercícios é: {total} kg");
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void ExibirMaisPesado()
    {
        Console.WriteLine("EXERCÍCIO MAIS PESADO");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            int index = cargas.IndexOf(cargas.Max());
            Console.WriteLine($"Exercício mais pesado: {nomes[index]}");
            Console.WriteLine($"Carga: {cargas[index]} kg");
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }

    static void RemoverExercicio()
    {
        Console.WriteLine("REMOVER EXERCÍCIO");
        if (nomes.Count == 0)
        {
            Console.WriteLine("Nenhum exercício cadastrado.");
        }
        else
        {
            Console.Write("Digite o nome do exercício a remover: ");
            string nomeRemover = Console.ReadLine();
            int index = nomes.FindIndex(n => n.Equals(nomeRemover, StringComparison.OrdinalIgnoreCase));
            if (index == -1)
            {
                Console.WriteLine("Exercício não encontrado.");
            }
            else
            {
                nomes.RemoveAt(index);
                grupos.RemoveAt(index);
                cargas.RemoveAt(index);
                repeticoes.RemoveAt(index);
                Console.WriteLine("Exercício removido com sucesso!");
            }
        }
        Console.WriteLine("\nPressione Enter para voltar ao menu...");
        Console.ReadLine();
    }
}
