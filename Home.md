Welcome to the JOGO-DE-XADREZ wiki!



class ChessPiece:
    def _init_(self, name, color):
        self.name = name
        self.color = color

    def _str_(self):
        return f"{self.color[0]}{self.name[0].upper()}"

class ChessBoard:
    def _init_(self):
        self.board = self.create_board()

    def create_board(self):
        board = [[None]*8 for _ in range(8)]

        # Peças pretas
        board[0] = [
            ChessPiece('rook', 'black'), ChessPiece('knight', 'black'),
            ChessPiece('bishop', 'black'), ChessPiece('queen', 'black'),
            ChessPiece('king', 'black'), ChessPiece('bishop', 'black'),
            ChessPiece('knight', 'black'), ChessPiece('rook', 'black')
        ]
        board[1] = [ChessPiece('pawn', 'black') for _ in range(8)]

        # Peças brancas
        board[6] = [ChessPiece('pawn', 'white') for _ in range(8)]
        board[7] = [
            ChessPiece('rook', 'white'), ChessPiece('knight', 'white'),
            ChessPiece('bishop', 'white'), ChessPiece('queen', 'white'),
            ChessPiece('king', 'white'), ChessPiece('bishop', 'white'),
            ChessPiece('knight', 'white'), ChessPiece('rook', 'white')
        ]

        return board

    def print_board(self):
        print("  a b c d e f g h")
        for i, row in enumerate(self.board):
            row_str = f"{8 - i} "
            for piece in row:
                row_str += f"{str(piece) if piece else '__'} "
            print(row_str + f"{8 - i}")
        print("  a b c d e f g h\n")

    def move_piece(self, start, end):
        s_row, s_col = 8 - int(start[1]), ord(start[0]) - ord('a')
        e_row, e_col = 8 - int(end[1]), ord(end[0]) - ord('a')

        piece = self.board[s_row][s_col]
        if not piece:
            print("Não há peça na posição inicial.")
            return False

        self.board[e_row][e_col] = piece
        self.board[s_row][s_col] = None
        return True

def main():
    board = ChessBoard()
    turn = 'white'

    while True:
        board.print_board()
        print(f"Turno: {turn}")
        move = input("Digite o movimento (ex: e2 e4) ou 'sair': ").lower()

        if move == 'sair':
            break

        try:
            start, end = move.split()
        except ValueError:
            print("Entrada inválida. Use o formato 'e2 e4'.")
            continue

        if board.move_piece(start, end):
            turn = 'black' if turn == 'white' else 'white'

if _name_ == "_main_":
    main()