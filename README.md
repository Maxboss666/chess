
import chess

board = chess.Board()

print("Игра в шахматы")
print("Вводи ход, например: e2e4")
print("Чтобы выйти, напиши: выход")

while not board.is_game_over():

    print(board)

    if board.turn == chess.WHITE:
        print("Ход белых")
    else:
        print("Ход черных")

    move_text = input("Твой ход: ").lower()

    if move_text == "выход":
        break

    try:
        move = chess.Move.from_uci(move_text)
    except ValueError:
        print("Неправильный формат хода!")
        continue

    if move not in board.legal_moves:
        print("Так ходить нельзя!")
        continue

    board.push(move)

    if board.is_check():
        print("Шах!")

if board.is_checkmate():
    winner = "черные" if board.turn == chess.WHITE else "белые"
    print("Мат! Победили", winner)
elif board.is_stalemate():
    print("Пат! Ничья")
elif board.is_game_over():
    print("Игра окончена:", board.result())
